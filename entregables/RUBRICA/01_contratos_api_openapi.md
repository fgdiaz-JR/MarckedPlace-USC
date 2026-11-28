# Contratos API y Documentación Técnica
**Proyecto:** MarcketPlace USC | **Criterio:** 15 puntos | **Módulos responsables:** Frontend Principal + M5 Seguimiento + M3 Notificaciones + M6 Contabilidad

---

## 1. Swagger / OpenAPI Actualizado

### M5 — Módulo de Seguimiento
**Base URL:** `https://marketplace-usc-seguimiento.onrender.com`  
**OpenAPI:** `https://marketplace-usc-seguimiento.onrender.com/openapi.json`

| Método | Endpoint | Descripción | Auth | Códigos HTTP |
|--------|----------|-------------|------|--------------|
| POST | `/api/seguimiento/` | Crear registro de seguimiento | JWT Bearer | 201, 400, 401, 422 |
| GET | `/api/seguimiento/{id}` | Obtener seguimiento por ID | JWT Bearer | 200, 401, 404 |
| PATCH | `/api/seguimiento/{id}/estado` | Actualizar estado del envío | JWT Bearer | 200, 400, 401, 404 |
| GET | `/api/seguimiento/comprador/{comprador_id}` | Listar envíos del comprador | JWT Bearer | 200, 401, 500 |
| GET | `/api/seguimiento/vendedor/{vendedor_id}` | Listar envíos del vendedor | JWT Bearer | 200, 401 |
| GET | `/health` | Health check del servicio | Público | 200 |

**Versión del contrato:** v1.0.1 (fix: removed `.order()` call — commit `998dc8d`)

#### DTO Crear Seguimiento (request)
```json
{
  "orden_id": "uuid-orden-123",
  "comprador_id": "uuid-comprador-456",
  "vendedor_id": "uuid-vendedor-789",
  "usuario_id": "uuid-usuario-123",
  "estado": "PENDIENTE_DESPACHO",
  "transportadora": "Servientrega",
  "numero_guia": "SV-20261127-001",
  "direccion_destino": "Calle 5 # 10-20, Cali"
}
```

#### DTO Respuesta Seguimiento (200 OK)
```json
{
  "id": "uuid-seguimiento-abc",
  "orden_id": "uuid-orden-123",
  "comprador_id": "uuid-comprador-456",
  "vendedor_id": "uuid-vendedor-789",
  "estado": "PENDIENTE_DESPACHO",
  "transportadora": "Servientrega",
  "numero_guia": "SV-20261127-001",
  "direccion_destino": "Calle 5 # 10-20, Cali",
  "created_at": "2026-11-27T18:00:00Z",
  "updated_at": "2026-11-27T18:00:00Z"
}
```

#### DTO Actualizar Estado (PATCH request)
```json
{
  "estado": "EN_CAMINO",
  "observacion": "Paquete en camino al destino"
}
```

**Estados válidos:** `PENDIENTE_DESPACHO`, `EN_CAMINO`, `ENTREGADO`, `DEVUELTO`

#### Respuesta Error 400
```json
{
  "detail": "Estado inválido. Los estados permitidos son: PENDIENTE_DESPACHO, EN_CAMINO, ENTREGADO, DEVUELTO"
}
```

#### Respuesta Health (200)
```json
{
  "status": "ok",
  "service": "seguimiento",
  "supabase": "connected"
}
```

---

### M3 — Módulo de Notificaciones
**Base URL:** `https://marketplace-usc-notificaciones.onrender.com`  
**OpenAPI:** `https://marketplace-usc-notificaciones.onrender.com/openapi.json`

| Método | Endpoint | Descripción | Auth | Códigos HTTP |
|--------|----------|-------------|------|--------------|
| POST | `/api/notificaciones/` | Crear y enviar notificación | JWT Bearer | 201, 400, 401, 422 |
| GET | `/api/notificaciones/{usuario_id}` | Listar notificaciones del usuario | JWT Bearer | 200, 401, 404 |
| PATCH | `/api/notificaciones/{id}/leer` | Marcar notificación como leída | JWT Bearer | 200, 401, 404 |
| GET | `/health` | Health check | Público | 200 |

#### DTO Crear Notificación (request)
```json
{
  "usuario_id": "uuid-usuario-123",
  "tipo": "ORDEN_CONFIRMADA",
  "titulo": "Tu orden fue confirmada",
  "mensaje": "La orden #ORD-001 ha sido confirmada y está siendo procesada.",
  "referencia_id": "uuid-orden-123",
  "referencia_tipo": "orden"
}
```

**Tipos válidos:** `ORDEN_CONFIRMADA`, `PAGO_RECIBIDO`, `ENVIO_INICIADO`, `ENTREGA_COMPLETADA`, `REEMBOLSO_PROCESADO`

#### DTO Respuesta (201)
```json
{
  "id": "uuid-notif-xyz",
  "usuario_id": "uuid-usuario-123",
  "tipo": "ORDEN_CONFIRMADA",
  "titulo": "Tu orden fue confirmada",
  "mensaje": "La orden #ORD-001 ha sido confirmada y está siendo procesada.",
  "leida": false,
  "created_at": "2026-11-27T18:30:00Z"
}
```

---

### M6 — Módulo de Contabilidad
**Base URL:** `https://marketplace-usc-contabilidad.onrender.com`  
**OpenAPI:** `https://marketplace-usc-contabilidad.onrender.com/openapi.json`

| Método | Endpoint | Descripción | Auth | Códigos HTTP |
|--------|----------|-------------|------|--------------|
| POST | `/api/contabilidad/transaccion` | Registrar transacción contable | JWT Bearer | 201, 400, 401 |
| GET | `/api/contabilidad/transacciones` | Listar transacciones | JWT Bearer (admin) | 200, 401, 403 |
| GET | `/api/contabilidad/comision/{orden_id}` | Consultar comisión de una orden | JWT Bearer | 200, 401, 404 |
| GET | `/health` | Health check | Público | 200 |

#### DTO Transacción (request)
```json
{
  "orden_id": "uuid-orden-123",
  "vendedor_id": "uuid-vendedor-789",
  "monto_subtotal": 150000,
  "monto_envio": 15000,
  "monto_total": 165000,
  "metodo_pago": "PSE",
  "tipo": "VENTA"
}
```

#### Reglas de negocio
- **Comisión:** 5% sobre `monto_subtotal` (sin IVA ni envío), entero COP
- **Envío gratis:** subtotal ≥ $200.000 COP
- **Envío fijo:** $15.000 COP
- **Escrow:** fondos retenidos 72h tras entrega antes de liberar al vendedor

#### Respuesta Health con tasa de comisión
```json
{
  "status": "ok",
  "service": "contabilidad",
  "commission_rate": "5.0%",
  "supabase": "connected"
}
```

---

## 2. Postman Collection Reutilizable

**Archivo:** `entregables/RUBRICA/MarcketPlace_USC.postman_collection.json` (ver archivo adjunto)

Variables de entorno Postman:
| Variable | Valor | Descripción |
|----------|-------|-------------|
| `BASE_SEGUIMIENTO` | `https://marketplace-usc-seguimiento.onrender.com` | URL M5 |
| `BASE_NOTIFICACIONES` | `https://marketplace-usc-notificaciones.onrender.com` | URL M3 |
| `BASE_CONTABILIDAD` | `https://marketplace-usc-contabilidad.onrender.com` | URL M6 |
| `BASE_ORDENES` | `https://ordenes-thaliana.onrender.com` | URL Eq1 |
| `BASE_PAGOS` | `https://marketplace-usc-pagos-staging.onrender.com` | URL Eq2 |
| `BASE_INVENTARIO` | `https://marketplace-equipo4.onrender.com` | URL Eq4 |
| `BASE_CATALOGO` | `https://marketplace-usc-catalogo.onrender.com` | URL Eq7 |
| `JWT_TOKEN` | `{{token}}` | Bearer token Supabase |
| `SUPABASE_URL` | `https://xmrlazemifmepyahqsrz.supabase.co` | Supabase central |

**Colecciones incluidas:**
- Autenticación (login, refresh token)
- M5 Seguimiento (CRUD completo + casos error)
- M3 Notificaciones (crear, listar, marcar leída)
- M6 Contabilidad (registrar transacción, consultar comisión)
- Integración Frontend→Servicios (flujo checkout completo)

---

## 3. Compatibilidad Interequipos

| Proveedor | Consumidor | Contrato | Validación | Estado |
|-----------|------------|----------|------------|--------|
| M5 Seguimiento | Frontend (checkout.html) | `GET /api/seguimiento/{id}/estado` | Frontend lee `estado` del JSON | **REAL** |
| M5 Seguimiento | Equipo 2 (Pagos) | `PATCH /api/seguimiento/{id}/estado` | POST pago → actualiza estado a EN_CAMINO | **REAL** |
| M3 Notificaciones | Frontend (notificaciones.js) | `GET /api/notificaciones/{userId}` | Navbar muestra badge | **REAL** |
| M6 Contabilidad | Equipo 1 (Órdenes) | `POST /api/contabilidad/transaccion` con `monto_subtotal` | Eq1 envía `subtotal` correcto (fix aplicado) | **REAL** |
| Eq7 Catálogo | Frontend (index.html) | `GET /api/catalogo` | Frontend renderiza productos | **REAL** |
| Eq4 Inventario | Eq1 (Órdenes) | `GET /api/inventario/productos/{id}` | Verifica stock antes de crear orden | **MOCK** |

> **Nota de integración:** El contrato entre M6 Contabilidad y Equipo 1 Órdenes fue corregido: el campo enviado cambió de `monto_bruto` a `monto_subtotal` (campo correcto según esquema M6). Ver fix en `Equipo 1/main.py` línea 644.
