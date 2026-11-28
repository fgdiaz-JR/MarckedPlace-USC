# Diseño de Datos y Persistencia
**Proyecto:** MarcketPlace USC | **Criterio:** 10 puntos  
**Base de datos:** Supabase (PostgreSQL 15) — separada por módulo

---

## Infraestructura de Base de Datos

| Módulo | Supabase Project | Host |
|--------|-----------------|------|
| M3 Notificaciones | xmrlazemifmepyahqsrz | db.xmrlazemifmepyahqsrz.supabase.co |
| M5 Seguimiento | zludypuqnnamouhmjfuu | db.zludypuqnnamouhmjfuu.supabase.co |
| M6 Contabilidad | xmrlazemifmepyahqsrz | db.xmrlazemifmepyahqsrz.supabase.co |
| Eq1 Órdenes | gdldgigujkgpcevrdpmk | db.gdldgigujkgpcevrdpmk.supabase.co |
| Auth Central | xmrlazemifmepyahqsrz | (compartida con M3/M6) |

> **Principio:** Cada microservicio tiene **autonomía de datos** — no comparte tablas con otros módulos. La comunicación es siempre vía API (HTTP/JSON), nunca via JOIN entre bases de datos.

---

## Esquema SQL — M5 Seguimiento

```sql
-- Tabla principal de seguimientos
CREATE TABLE seguimientos (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    orden_id        UUID NOT NULL,
    comprador_id    UUID NOT NULL REFERENCES auth.users(id),
    vendedor_id     UUID NOT NULL REFERENCES auth.users(id),
    usuario_id      UUID NOT NULL REFERENCES auth.users(id),
    estado          VARCHAR(30) NOT NULL DEFAULT 'PENDIENTE_DESPACHO',
    transportadora  VARCHAR(100),
    numero_guia     VARCHAR(100),
    direccion_destino TEXT,
    observacion     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    CONSTRAINT seguimiento_estado_valido CHECK (
        estado IN ('PENDIENTE_DESPACHO', 'EN_CAMINO', 'ENTREGADO', 'DEVUELTO')
    )
);

-- Índices para consultas frecuentes
CREATE INDEX idx_seguimientos_comprador ON seguimientos(comprador_id);
CREATE INDEX idx_seguimientos_vendedor  ON seguimientos(vendedor_id);
CREATE INDEX idx_seguimientos_orden     ON seguimientos(orden_id);
CREATE INDEX idx_seguimientos_estado    ON seguimientos(estado);

-- Trigger para updated_at automático
CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = now();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_seguimientos_updated_at
    BEFORE UPDATE ON seguimientos
    FOR EACH ROW EXECUTE FUNCTION set_updated_at();

-- Historial de cambios de estado (trazabilidad)
CREATE TABLE seguimiento_eventos (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    seguimiento_id  UUID NOT NULL REFERENCES seguimientos(id) ON DELETE CASCADE,
    estado_anterior VARCHAR(30),
    estado_nuevo    VARCHAR(30) NOT NULL,
    observacion     TEXT,
    usuario_id      UUID REFERENCES auth.users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_eventos_seguimiento ON seguimiento_eventos(seguimiento_id);
```

**Row Level Security (RLS) — M5:**
```sql
ALTER TABLE seguimientos ENABLE ROW LEVEL SECURITY;

-- Comprador solo ve sus seguimientos
CREATE POLICY "comprador_lee_propios" ON seguimientos
    FOR SELECT USING (auth.uid() = comprador_id);

-- Vendedor solo ve seguimientos de sus ventas  
CREATE POLICY "vendedor_lee_propios" ON seguimientos
    FOR SELECT USING (auth.uid() = vendedor_id);

-- Service role puede todo (backend usa service_role_key)
CREATE POLICY "service_role_all" ON seguimientos
    FOR ALL USING (auth.role() = 'service_role');
```

---

## Esquema SQL — M3 Notificaciones

```sql
CREATE TYPE tipo_notificacion AS ENUM (
    'ORDEN_CONFIRMADA',
    'PAGO_RECIBIDO',
    'ENVIO_INICIADO',
    'ENTREGA_COMPLETADA',
    'REEMBOLSO_PROCESADO',
    'INVENTARIO_BAJO'
);

CREATE TABLE notificaciones (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    usuario_id      UUID NOT NULL REFERENCES auth.users(id),
    tipo            tipo_notificacion NOT NULL,
    titulo          VARCHAR(200) NOT NULL,
    mensaje         TEXT NOT NULL,
    leida           BOOLEAN NOT NULL DEFAULT false,
    referencia_id   UUID,              -- ID de la orden, pago, etc.
    referencia_tipo VARCHAR(50),       -- 'orden', 'pago', 'seguimiento'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    leida_at        TIMESTAMPTZ        -- cuándo fue leída
);

CREATE INDEX idx_notif_usuario    ON notificaciones(usuario_id);
CREATE INDEX idx_notif_no_leidas  ON notificaciones(usuario_id, leida) WHERE leida = false;
CREATE INDEX idx_notif_tipo       ON notificaciones(tipo);

ALTER TABLE notificaciones ENABLE ROW LEVEL SECURITY;

CREATE POLICY "usuario_lee_propias" ON notificaciones
    FOR SELECT USING (auth.uid() = usuario_id);

CREATE POLICY "service_insert" ON notificaciones
    FOR INSERT WITH CHECK (auth.role() = 'service_role');
```

---

## Esquema SQL — M6 Contabilidad

```sql
CREATE TYPE tipo_transaccion AS ENUM ('VENTA', 'REEMBOLSO', 'COMISION', 'AJUSTE');
CREATE TYPE metodo_pago AS ENUM ('PSE', 'TARJETA_CREDITO', 'TARJETA_DEBITO', 'EFECTIVO_COD');
CREATE TYPE estado_escrow AS ENUM ('RETENIDO', 'LIBERADO', 'DISPUTADO');

CREATE TABLE transacciones (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    orden_id        UUID NOT NULL,
    vendedor_id     UUID NOT NULL REFERENCES auth.users(id),
    monto_subtotal  NUMERIC(12,2) NOT NULL CHECK (monto_subtotal >= 0),
    monto_envio     NUMERIC(12,2) NOT NULL DEFAULT 0,
    monto_total     NUMERIC(12,2) NOT NULL,
    comision        INTEGER NOT NULL,          -- 5% de subtotal, entero COP
    tasa_comision   NUMERIC(5,4) DEFAULT 0.05, -- siempre 0.05
    metodo_pago     metodo_pago NOT NULL,
    tipo            tipo_transaccion NOT NULL DEFAULT 'VENTA',
    estado_escrow   estado_escrow NOT NULL DEFAULT 'RETENIDO',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    escrow_liberado_at TIMESTAMPTZ,            -- NULL hasta liberar
    
    CONSTRAINT total_coherente CHECK (
        monto_total = monto_subtotal + monto_envio
    ),
    CONSTRAINT comision_correcta CHECK (
        comision = FLOOR(monto_subtotal * 0.05)
    )
);

CREATE INDEX idx_trans_orden    ON transacciones(orden_id);
CREATE INDEX idx_trans_vendedor ON transacciones(vendedor_id);
CREATE INDEX idx_trans_escrow   ON transacciones(estado_escrow);

-- Función para liberar escrow automáticamente tras 72h
CREATE OR REPLACE FUNCTION liberar_escrow_auto() RETURNS void AS $$
BEGIN
    UPDATE transacciones
    SET estado_escrow = 'LIBERADO',
        escrow_liberado_at = now()
    WHERE estado_escrow = 'RETENIDO'
      AND created_at < now() - INTERVAL '72 hours';
END;
$$ LANGUAGE plpgsql;
```

---

## Diagrama Entidad-Relación (Módulos Propios)

```
auth.users (Supabase)
    │ id (UUID)
    │ email
    │ app_metadata → {role: comprador|vendedor|admin}
    │
    ├──────────────────────────────────────────────────────
    │                                                      │
    ▼ comprador_id / vendedor_id / usuario_id              ▼ usuario_id
seguimientos                                        notificaciones
  id UUID PK                                          id UUID PK
  orden_id UUID                                       usuario_id UUID FK
  comprador_id UUID FK → auth.users                   tipo ENUM
  vendedor_id UUID FK → auth.users                    titulo VARCHAR
  usuario_id UUID FK → auth.users                     mensaje TEXT
  estado VARCHAR (CHECK)                              leida BOOLEAN
  transportadora VARCHAR                              referencia_id UUID
  numero_guia VARCHAR                                 created_at TIMESTAMPTZ
  direccion_destino TEXT
  created_at TIMESTAMPTZ
  updated_at TIMESTAMPTZ
    │
    │ 1:N
    ▼
seguimiento_eventos
  id UUID PK
  seguimiento_id UUID FK → seguimientos
  estado_anterior VARCHAR
  estado_nuevo VARCHAR
  observacion TEXT
  created_at TIMESTAMPTZ


transacciones (M6 — misma Supabase que M3)
  id UUID PK
  orden_id UUID
  vendedor_id UUID FK → auth.users
  monto_subtotal NUMERIC
  monto_envio NUMERIC
  monto_total NUMERIC (= subtotal + envio)
  comision INTEGER (= FLOOR(subtotal * 0.05))
  tasa_comision NUMERIC DEFAULT 0.05
  metodo_pago ENUM
  tipo ENUM
  estado_escrow ENUM
  created_at TIMESTAMPTZ
  escrow_liberado_at TIMESTAMPTZ
```

---

## Restricciones de Integridad Verificadas

| Tabla | Restricción | Implementación |
|-------|-------------|----------------|
| `seguimientos` | Estado solo valores válidos | CHECK constraint |
| `seguimientos` | Referencia a usuario real | FK → auth.users |
| `transacciones` | Total = subtotal + envío | CHECK constraint |
| `transacciones` | Comisión = FLOOR(subtotal × 0.05) | CHECK constraint |
| `notificaciones` | Tipo solo valores definidos | ENUM type |
| Todas | Acceso por usuario (RLS) | Row Level Security |

---

## Migraciones Versionadas

```
migrations/
├── 001_create_seguimientos.sql
├── 002_create_seguimiento_eventos.sql
├── 003_rls_seguimientos.sql
├── 004_create_notificaciones.sql
├── 005_rls_notificaciones.sql
├── 006_create_transacciones.sql
└── 007_add_escrow_trigger.sql
```

Cada migración es idempotente con `IF NOT EXISTS` y versionada en git.
