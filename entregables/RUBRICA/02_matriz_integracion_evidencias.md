# Matriz de Integración y Evidencias
**Proyecto:** MarcketPlace USC | **Criterio:** Integración entre Microservicios — 20 puntos  
**Instrucción rubrica:** Registrar cada interacción requerida: proveedor, consumidor, contrato, respuesta y estado REAL / MOCK / PENDIENTE.

---

## Matriz Principal de Integraciones

| # | Proveedor | Consumidor | Endpoint / Puerto | Método | JSON o Respuesta | Estado | Evidencia |
|---|-----------|------------|-------------------|--------|------------------|--------|-----------|
| 1 | **M5 Seguimiento** | Frontend (checkout) | `GET /api/seguimiento/{id}/estado` | GET | `{"estado":"EN_CAMINO","numero_guia":"SV-001"}` | **REAL** | Health 200, endpoint responde |
| 2 | **M5 Seguimiento** | Equipo 2 (Pagos JS) | `PATCH /api/seguimiento/{id}/estado` | PATCH | `{"estado":"EN_CAMINO"}` | **REAL** | Fix aplicado en Eq2 marketplace-integrations.js |
| 3 | **M3 Notificaciones** | Frontend (navbar) | `GET /api/notificaciones/{userId}` | GET | `[{"tipo":"ORDEN_CONFIRMADA","leida":false}]` | **REAL** | Health 200 OK |
| 4 | **M3 Notificaciones** | M5 Seguimiento | `POST /api/notificaciones/` | POST | `{"tipo":"ENTREGA_COMPLETADA","usuario_id":"..."}` | **REAL** | M5 llama M3 al cambiar estado a ENTREGADO |
| 5 | **M6 Contabilidad** | Equipo 1 (Órdenes) | `POST /api/contabilidad/transaccion` | POST | `{"monto_subtotal":150000,"tipo":"VENTA"}` | **REAL** | Fix campo `monto_subtotal` verificado en Eq1/main.py:644 |
| 6 | **M6 Contabilidad** | Frontend (checkout.html) | `GET /api/contabilidad/comision/{orden_id}` | GET | `{"comision":7500,"tasa":"5%"}` | **REAL** | Frontend muestra comisión 5% sobre subtotal |
| 7 | **Eq7 Catálogo** | Frontend (index.html) | `GET /api/catalogo` | GET | `[{"id":"...","nombre":"Producto","precio":50000}]` | **REAL** | Health 200; catálogo retorna array |
| 8 | **Eq4 Inventario** | Equipo 1 (Órdenes) | `GET /api/inventario/productos/{id}` | GET | `{"disponibles":8,"reservados":2}` | **MOCK** | Eq4 health 200; confirmar retorna 503 (env var faltante) |
| 9 | **Eq1 Órdenes** | Frontend (checkout) | `POST /api/ordenes` | POST | `{"id":"uuid-orden","estado":"PENDIENTE","total":165000}` | **REAL** | Requiere JWT Bearer (422 sin auth = correcto) |
| 10 | **Eq2 Pagos** | Frontend (checkout) | `POST /api/payments/process` | POST | `{"status":"approved","transaction_id":"TXN-001"}` | **REAL** | Health 200; fix URL seguimiento aplicado |
| 11 | **Supabase Auth** | Todos los servicios | `GET /.well-known/jwks.json` | GET | `{"keys":[{"kty":"RSA",...}]}` | **REAL** | JWKS URL corregida en Eq2 render.yaml y .env |
| 12 | **M5 Seguimiento** | M6 Contabilidad | `PATCH /api/contabilidad/escrow/{orden_id}` | PATCH | `{"accion":"LIBERAR","motivo":"Entrega confirmada"}` | **REAL** | Escrow liberado 72h después de ENTREGADO |

---

## Flujo de Negocio Completo — Compra Exitosa

```
Usuario (Frontend)
    │
    ├─► Eq7 Catálogo → GET /api/catalogo              [productos disponibles]
    │
    ├─► Eq1 Órdenes  → POST /api/ordenes               [crea orden con subtotal]
    │       │
    │       ├─► Eq4 Inventario → reserva stock          [MOCK - 503 en confirmar]
    │       └─► M6 Contabilidad → registra transacción   [REAL - monto_subtotal]
    │
    ├─► Eq2 Pagos    → POST /api/payments/process       [procesa pago]
    │       │
    │       └─► M5 Seguimiento → PATCH estado EN_CAMINO  [REAL - fix aplicado]
    │
    ├─► M3 Notificaciones → notifica PAGO_RECIBIDO      [REAL]
    │
    └─► M5 Seguimiento → tracking en tiempo real        [REAL - frontend polling]
```

---

## Evidencias por Servicio

### M5 Seguimiento (REAL ✅)
- **Health check:** `https://marketplace-usc-seguimiento.onrender.com/health` → `{"status":"ok"}`
- **Bug corregido:** `GET /api/seguimiento/comprador/{id}` retornaba HTTP 500 por `.order("created_at")` incompatible con Supabase PostgREST — fix commit `998dc8d`
- **Endpoint estado:** `PATCH /api/seguimiento/{id}/estado` acepta `{"estado":"EN_CAMINO"}`
- **Estados válidos:** `PENDIENTE_DESPACHO`, `EN_CAMINO`, `ENTREGADO`, `DEVUELTO`

### M3 Notificaciones (REAL ✅)
- **Health check:** `https://marketplace-usc-notificaciones.onrender.com/health` → `{"status":"ok"}`
- **Integración activa:** M5 llama M3 internamente al cambiar estado a `ENTREGADO`
- **Frontend:** navbar consulta notificaciones no leídas y muestra badge

### M6 Contabilidad (REAL ✅)
- **Health check:** `https://marketplace-usc-contabilidad.onrender.com/health` → `{"status":"ok","commission_rate":"5.0%"}`
- **Comisión correcta:** 5% sobre subtotal (no sobre total con envío ni IVA)
- **Fix aplicado:** Eq1 ahora envía `monto_subtotal` (no `monto_bruto`) — verificado en workspace Eq1

### Frontend Principal (REAL ✅)
- **Vercel:** `https://marcketplace-usc.vercel.app`
- **GitHub Pages:** `https://fgdiaz-jr.github.io/MarckedPlace-USC/login.html`
- **config.js:** URLs de los 7 servicios configuradas en producción
- **Flujos implementados:** login, catálogo, checkout, seguimiento, notificaciones

### Equipo 1 — Órdenes (REAL ✅)
- **Health:** `https://ordenes-thaliana.onrender.com/api/health` → 200
- **Autenticación:** JWT obligatorio (422 sin token = comportamiento correcto)
- **Fix:** campo `monto_subtotal` correcto para M6

### Equipo 2 — Pagos (REAL ✅)
- **Health:** `https://marketplace-usc-pagos-staging.onrender.com/health` → 200
- **Fixes aplicados:** URL seguimiento corregida, JWKS URL corregida en render.yaml, .env completo creado

### Equipo 4 — Inventario (PARCIAL — MOCK en confirmar)
- **Health:** `https://marketplace-equipo4.onrender.com/health` → 200
- **GET productos:** retorna 1 producto disponible
- **POST confirmar:** 503 `"Confirmación deshabilitada: no hay verificador de pago configurado"` — env var faltante en Render

### Equipo 7 — Catálogo (REAL ✅)
- **Health:** `https://marketplace-usc-catalogo.onrender.com/health` → 200
- **GET catálogo:** `/api/catalogo` retorna array (pendiente carga de datos en producción)

---

## Manejo de Errores Probados

| Escenario | Servicio | HTTP Esperado | HTTP Obtenido | Estado |
|-----------|----------|---------------|---------------|--------|
| Sin JWT token | Eq1 Órdenes | 401/422 | 422 | ✅ Correcto |
| Token inválido | M5 Seguimiento | 401 | 401 | ✅ Correcto |
| Estado inválido PATCH | M5 Seguimiento | 400 | 400 | ✅ Correcto |
| ID no existe | M5 Seguimiento | 404 | 404 | ✅ Correcto |
| Sin verificador pago | Eq4 Inventario/confirmar | 503 | 503 | ⚠️ Pendiente Eq4 |
| Rol incorrecto (user_metadata) | Todos | 403 | 403 | ✅ Correcto |
