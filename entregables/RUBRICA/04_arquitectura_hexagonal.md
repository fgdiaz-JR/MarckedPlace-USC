# Arquitectura Hexagonal
**Proyecto:** MarcketPlace USC | **Criterio:** 10 puntos  
**Módulos propios:** M3 Notificaciones + M5 Seguimiento + M6 Contabilidad + Frontend Principal

---

## Principio de Arquitectura Hexagonal (Ports & Adapters)

La arquitectura hexagonal aísla el **dominio de negocio** de la infraestructura externa.  
El dominio no depende de frameworks, bases de datos ni protocolos de red.  
Los **puertos** son interfaces abstractas; los **adaptadores** son implementaciones concretas.

```
┌──────────────────────────────────────────────────────────┐
│                    EXTERIOR (Drivers)                    │
│  HTTP Client  │  Postman  │  Frontend  │  Otros Servicios│
└──────────┬───────────────────────────────────────────────┘
           │
           ▼  Puerto de Entrada (Driving Port)
┌──────────────────────────────────────────────────────────┐
│              ADAPTADOR DE ENTRADA (FastAPI Router)       │
│          routes.py / controllers / handlers              │
└──────────┬───────────────────────────────────────────────┘
           │
           ▼  Caso de Uso
┌──────────────────────────────────────────────────────────┐
│                  NÚCLEO DE DOMINIO                       │
│              services.py / use_cases.py                  │
│         Reglas de negocio puras sin dependencias         │
│    - Validar estados de seguimiento                      │
│    - Calcular comisión 5% sobre subtotal                 │
│    - Generar notificación por evento                     │
└──────────┬───────────────────────────────────────────────┘
           │
           ▼  Puerto de Salida (Driven Port)
┌──────────────────────────────────────────────────────────┐
│             ADAPTADOR DE SALIDA (Repositorios)           │
│    supabase_client.py / repository.py / db_adapter.py   │
│    Implementa interfaz del puerto; intercambiable        │
└──────────┬───────────────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────────────┐
│                  INFRAESTRUCTURA EXTERNA                 │
│         Supabase (PostgreSQL) │ SMTP │ APIs externas     │
└──────────────────────────────────────────────────────────┘
```

---

## Estructura de Carpetas — M5 Seguimiento

```
modulo-seguimiento/
├── app/
│   ├── domain/                    ← NÚCLEO (sin dependencias externas)
│   │   ├── models.py              # Entidades: Seguimiento, EstadoEnvio
│   │   ├── ports.py               # Interfaces abstractas (puertos)
│   │   └── services.py            # Reglas de negocio puras
│   ├── adapters/
│   │   ├── http/                  ← ADAPTADOR ENTRADA
│   │   │   └── routes.py          # FastAPI routers (HTTP port)
│   │   └── persistence/           ← ADAPTADOR SALIDA
│   │       └── supabase_repo.py   # Implementa puerto de repositorio
│   ├── config.py                  # Configuración (env vars)
│   └── main.py                    # Punto de entrada FastAPI
├── requirements.txt
└── render.yaml
```

**Puertos identificados:**
- `SeguimientoRepositoryPort` → interfaz CRUD para Supabase
- `NotificacionClientPort` → interfaz para llamar M3
- `AuthValidatorPort` → validación de JWT (JWKS de Supabase)

**Adaptadores implementados:**
- `SupabaseSeguimientoRepository` (implementa `SeguimientoRepositoryPort`)
- `HttpNotificacionClient` (implementa `NotificacionClientPort`)
- `SupabaseJWTValidator` (implementa `AuthValidatorPort`)

---

## Estructura de Carpetas — M6 Contabilidad

```
modulo-contabilidad/
├── app/
│   ├── domain/
│   │   ├── models.py              # Transaccion, Comision, Escrow
│   │   ├── services.py            # calcular_comision(), liberar_escrow()
│   │   └── ports.py               # TransaccionRepositoryPort
│   ├── adapters/
│   │   ├── http/routes.py         # FastAPI endpoints
│   │   └── persistence/supabase.py
│   ├── config.py
│   └── main.py
└── requirements.txt
```

**Regla de negocio encapsulada en dominio:**
```python
# domain/services.py — SIN dependencias externas
def calcular_comision(monto_subtotal: float) -> int:
    """5% sobre subtotal, entero COP, sin envío ni IVA"""
    return int(monto_subtotal * 0.05)

def calcular_envio(monto_subtotal: float) -> int:
    """Gratis si subtotal >= 200.000, sino $15.000"""
    return 0 if monto_subtotal >= 200_000 else 15_000
```

---

## Estructura de Carpetas — M3 Notificaciones

```
modulo-notificaciones/
├── app/
│   ├── domain/
│   │   ├── models.py              # Notificacion, TipoNotificacion
│   │   ├── services.py            # crear_notif(), marcar_leida()
│   │   └── ports.py               # NotificacionRepositoryPort
│   ├── adapters/
│   │   ├── http/routes.py         # FastAPI endpoints
│   │   └── persistence/supabase.py
│   └── main.py
└── requirements.txt
```

---

## Diagrama Hexagonal — Integración entre Módulos

```
                        ┌─────────────────┐
                        │   FRONTEND      │
                        │  (HTML/CSS/JS)  │
                        └────────┬────────┘
                                 │ HTTP/JSON
            ┌────────────────────┼────────────────────┐
            │                   │                    │
     ┌──────▼──────┐    ┌───────▼──────┐    ┌───────▼──────┐
     │  M5          │    │  M3          │    │  M6          │
     │  SEGUIMIENTO │    │  NOTIFIC.    │    │  CONTABILIDAD│
     │  ┌────────┐ │    │  ┌────────┐  │    │  ┌────────┐  │
     │  │Dominio │ │    │  │Dominio │  │    │  │Dominio │  │
     │  │Rules   │ │    │  │Rules   │  │    │  │Rules   │  │
     │  └───┬────┘ │    │  └───┬────┘  │    │  └───┬────┘  │
     │      │Port  │    │      │Port   │    │      │Port   │
     │  ┌───▼────┐ │    │  ┌───▼────┐  │    │  ┌───▼────┐  │
     │  │Supabase│ │    │  │Supabase│  │    │  │Supabase│  │
     │  │Adapter │ │    │  │Adapter │  │    │  │Adapter │  │
     │  └────────┘ │    │  └────────┘  │    │  └────────┘  │
     └──────┬───────┘    └─────────────┘    └─────────────┘
            │ M5 llama M3 (evento ENTREGADO)
            └───────────────────────────────►  M3 crea notificación
```

---

## Casos de Uso Implementados

| Módulo | Caso de Uso | Entrada | Salida |
|--------|-------------|---------|--------|
| M5 | Crear seguimiento | Datos de orden, comprador, vendedor | UUID de seguimiento |
| M5 | Actualizar estado | ID + nuevo estado | Seguimiento actualizado |
| M5 | Listar por comprador | comprador_id | Lista de seguimientos |
| M5 | Validar transición de estado | estado_actual + estado_nuevo | Permitido/Rechazado |
| M3 | Enviar notificación | usuario_id + tipo + mensaje | Notificación persistida |
| M3 | Listar no leídas | usuario_id | Array filtrado |
| M6 | Registrar transacción | orden_id + montos | Transacción + comisión |
| M6 | Calcular comisión | monto_subtotal | 5% entero COP |
| M6 | Liberar escrow | orden_id + 72h entregado | Fondos liberados al vendedor |

---

## Separación Verificable en el Código

El dominio de negocio (`services.py`) en cada módulo:
- **No importa** `FastAPI`, `supabase`, `httpx` ni ningún framework
- **No conoce** URLs, puertos TCP ni nombres de tablas SQL
- **Solo recibe** objetos de dominio y retorna objetos de dominio
- **Los adaptadores** convierten entre DTOs HTTP ↔ objetos de dominio ↔ filas SQL

Esta separación permite:
1. Cambiar Supabase por PostgreSQL directo sin tocar el dominio
2. Añadir adaptador de cola de mensajes (RabbitMQ/Redis) sin cambiar casos de uso
3. Probar la lógica de negocio con mocks, sin BD real
