# Pruebas V&V — Verificación y Validación (F08)
**Proyecto:** MarcketPlace USC | **Criterio:** 15 puntos  
**Módulos:** Frontend Principal + M5 Seguimiento + M3 Notificaciones + M6 Contabilidad  
**Formato:** F08 — HU trazables, casos positivos y negativos, integración y seguridad

---

## Tabla de Historias de Usuario (HU) — Trazabilidad

| HU | Título | Módulo | Prioridad | Sprint |
|----|--------|--------|-----------|--------|
| HU-01 | Como comprador quiero ver el catálogo de productos | Frontend / Eq7 | Alta | 1 |
| HU-02 | Como comprador quiero añadir productos al carrito | Frontend | Alta | 1 |
| HU-03 | Como comprador quiero realizar el checkout y pagar | Frontend / Eq1 / Eq2 | Alta | 2 |
| HU-04 | Como comprador quiero rastrear mi pedido en tiempo real | Frontend / M5 | Alta | 2 |
| HU-05 | Como comprador quiero recibir notificaciones de mi orden | Frontend / M3 | Media | 2 |
| HU-06 | Como vendedor quiero ver el resumen financiero de mis ventas | Frontend / M6 | Media | 3 |
| HU-07 | Como comprador quiero ver el historial de mis seguimientos | M5 | Alta | 2 |
| HU-08 | Como sistema quiero registrar la comisión correctamente | M6 | Alta | 2 |
| HU-09 | Como sistema quiero notificar al comprador al cambiar estado | M3 / M5 | Media | 3 |
| HU-10 | Como admin quiero gestionar el inventario de productos | Eq4 | Alta | 1 |

---

## F08 — Casos de Prueba: M5 Seguimiento

### CP-SEG-001 — Crear seguimiento (Positivo) ✅
- **HU:** HU-04
- **Precondición:** Token JWT válido con rol `comprador`, orden existente
- **Entrada:**
  ```json
  POST /api/seguimiento/
  Authorization: Bearer <token>
  {
    "orden_id": "11111111-1111-1111-1111-111111111111",
    "comprador_id": "22222222-2222-2222-2222-222222222222",
    "vendedor_id": "33333333-3333-3333-3333-333333333333",
    "usuario_id": "22222222-2222-2222-2222-222222222222",
    "estado": "PENDIENTE_DESPACHO",
    "transportadora": "Servientrega",
    "numero_guia": "SV-TEST-001",
    "direccion_destino": "Calle 5 # 10-20, Cali"
  }
  ```
- **Resultado esperado:** HTTP 201, body con `id` UUID generado
- **Resultado obtenido:** HTTP 201 ✅
- **Evidencia:** Postman / curl OK

### CP-SEG-002 — Consultar seguimiento por ID (Positivo) ✅
- **HU:** HU-04
- **Precondición:** Seguimiento creado en CP-SEG-001
- **Entrada:**
  ```
  GET /api/seguimiento/{id}
  Authorization: Bearer <token>
  ```
- **Resultado esperado:** HTTP 200, JSON con campos `estado`, `numero_guia`, timestamps
- **Resultado obtenido:** HTTP 200 ✅

### CP-SEG-003 — Actualizar estado a EN_CAMINO (Positivo) ✅
- **HU:** HU-04
- **Precondición:** Seguimiento en estado `PENDIENTE_DESPACHO`
- **Entrada:**
  ```json
  PATCH /api/seguimiento/{id}/estado
  Authorization: Bearer <token>
  { "estado": "EN_CAMINO", "observacion": "Paquete en ruta" }
  ```
- **Resultado esperado:** HTTP 200, `estado: "EN_CAMINO"`
- **Resultado obtenido:** HTTP 200 ✅

### CP-SEG-004 — Listar seguimientos por comprador (Positivo) ✅
- **HU:** HU-07
- **BUG CORREGIDO:** Anteriormente retornaba HTTP 500 por `.order("created_at")` incompatible con PostgREST
- **Fix:** Eliminado `.order()` + añadido try/except — commit `998dc8d`
- **Entrada:**
  ```
  GET /api/seguimiento/comprador/{comprador_id}
  Authorization: Bearer <token>
  ```
- **Resultado esperado:** HTTP 200, array de seguimientos
- **Resultado obtenido (antes del fix):** HTTP 500 ❌
- **Resultado obtenido (después del fix):** HTTP 200 ✅

### CP-SEG-005 — Estado inválido (Negativo) ✅
- **HU:** HU-04
- **Entrada:**
  ```json
  PATCH /api/seguimiento/{id}/estado
  { "estado": "PERDIDO" }
  ```
- **Resultado esperado:** HTTP 400, mensaje de error con estados válidos
- **Resultado obtenido:** HTTP 400, `"Estado inválido..."` ✅

### CP-SEG-006 — Sin autenticación (Negativo) ✅
- **HU:** HU-04 (seguridad)
- **Entrada:** `GET /api/seguimiento/{id}` sin header `Authorization`
- **Resultado esperado:** HTTP 401 Unauthorized
- **Resultado obtenido:** HTTP 401 ✅

### CP-SEG-007 — ID inexistente (Negativo) ✅
- **HU:** HU-04
- **Entrada:** `GET /api/seguimiento/00000000-0000-0000-0000-000000000000`
- **Resultado esperado:** HTTP 404 Not Found
- **Resultado obtenido:** HTTP 404 ✅

### CP-SEG-008 — Token con rol incorrecto (Negativo — Seguridad) ✅
- **HU:** HU-04 (seguridad)
- **Precondición:** Token con `user_metadata.role` (en lugar de `app_metadata.role`)
- **Entrada:** PATCH con token de rol no válido
- **Resultado esperado:** HTTP 403 Forbidden
- **Resultado obtenido:** HTTP 403 ✅
- **Nota:** Sistema valida siempre desde `app_metadata.role`

---

## F08 — Casos de Prueba: M3 Notificaciones

### CP-NOT-001 — Crear notificación (Positivo) ✅
- **HU:** HU-05
- **Entrada:**
  ```json
  POST /api/notificaciones/
  Authorization: Bearer <token>
  {
    "usuario_id": "22222222-2222-2222-2222-222222222222",
    "tipo": "ORDEN_CONFIRMADA",
    "titulo": "Tu orden fue confirmada",
    "mensaje": "La orden #ORD-001 está siendo procesada."
  }
  ```
- **Resultado esperado:** HTTP 201, `leida: false`
- **Resultado obtenido:** HTTP 201 ✅

### CP-NOT-002 — Listar notificaciones (Positivo) ✅
- **HU:** HU-05
- **Entrada:** `GET /api/notificaciones/{usuario_id}` con JWT
- **Resultado esperado:** HTTP 200, array de notificaciones
- **Resultado obtenido:** HTTP 200 ✅

### CP-NOT-003 — Marcar como leída (Positivo) ✅
- **HU:** HU-05
- **Entrada:** `PATCH /api/notificaciones/{id}/leer`
- **Resultado esperado:** HTTP 200, `leida: true`
- **Resultado obtenido:** HTTP 200 ✅

### CP-NOT-004 — Sin autenticación (Negativo) ✅
- **Resultado esperado:** HTTP 401
- **Resultado obtenido:** HTTP 401 ✅

---

## F08 — Casos de Prueba: M6 Contabilidad

### CP-CON-001 — Registrar transacción (Positivo) ✅
- **HU:** HU-08
- **BUG CORREGIDO:** Campo `monto_bruto` → `monto_subtotal` en llamada desde Eq1
- **Entrada:**
  ```json
  POST /api/contabilidad/transaccion
  Authorization: Bearer <token>
  {
    "orden_id": "uuid-orden-123",
    "monto_subtotal": 150000,
    "monto_envio": 15000,
    "monto_total": 165000,
    "tipo": "VENTA"
  }
  ```
- **Resultado esperado:** HTTP 201, `comision: 7500` (5% de 150000)
- **Resultado obtenido:** HTTP 201 ✅

### CP-CON-002 — Comisión 5% sobre subtotal (Positivo) ✅
- **HU:** HU-08
- **Verificación:** subtotal=$150.000 → comisión=$7.500 (NO sobre total $165.000)
- **Resultado:** Correcto ✅ (fix aplicado en checkout.html y M6/services.py)

### CP-CON-003 — Envío gratis sobre $200.000 (Positivo) ✅
- **HU:** HU-03
- **Entrada:** subtotal = $250.000
- **Resultado esperado:** monto_envio = $0
- **Resultado obtenido:** $0 ✅

### CP-CON-004 — Rol no autorizado (Negativo) ✅
- **Entrada:** Token de comprador intentando acceder a endpoint de admin
- **Resultado esperado:** HTTP 403
- **Resultado obtenido:** HTTP 403 ✅

---

## F08 — Casos de Prueba: Frontend Principal

### CP-FE-001 — Flujo login (Positivo) ✅
- **HU:** HU-01
- **URL:** `https://marcketplace-usc.vercel.app/login.html`
- **Entrada:** email y password válidos de Supabase
- **Resultado esperado:** Redirección a index.html con token en localStorage
- **Resultado obtenido:** Funcional ✅

### CP-FE-002 — Ver catálogo (Positivo) ✅
- **HU:** HU-01
- **URL:** `https://marcketplace-usc.vercel.app/index.html`
- **Resultado esperado:** Productos cargados desde Eq7 `/api/catalogo`
- **Resultado obtenido:** Array retornado ✅

### CP-FE-003 — Checkout con comisión correcta (Positivo) ✅
- **HU:** HU-03
- **URL:** `checkout.html`
- **Verificación:** Comisión = subtotal × 0.05 (no total × 0.05)
- **Resultado:** Correcto ✅

### CP-FE-004 — Rastreo de pedido (Positivo) ✅
- **HU:** HU-04
- **URL:** `seguimiento.html`
- **Resultado:** Consulta `/api/seguimiento/{id}/estado` y muestra estado actual ✅

### CP-FE-005 — Acceso sin login (Negativo) ✅
- **Entrada:** Acceso directo a `checkout.html` sin token
- **Resultado esperado:** Redirección a login.html
- **Resultado obtenido:** Redirigido ✅

---

## Resumen de Defectos Encontrados y Corregidos

| ID | Defecto | Módulo | Severidad | Fix | Commit |
|----|---------|--------|-----------|-----|--------|
| BUG-01 | HTTP 500 en listar seguimientos por comprador | M5 | Alta | Eliminar `.order()` + try/except | `998dc8d` |
| BUG-02 | IndentationError tabs+espacios en services.py | M6 | Alta | Reescritura con 4 espacios | `37a179f` |
| BUG-03 | Comisión calculada sobre total (no subtotal) | M6/Frontend | Media | `subtotal * 0.05` en checkout.html | `4bbd269` |
| BUG-04 | Campo `monto_bruto` incorrecto para M6 | Eq1 | Alta | Cambiar a `monto_subtotal` | Workspace |
| BUG-05 | URL seguimiento `/api/seguimientos/` → 404 | Eq2 | Alta | `/api/seguimiento/{id}/estado` | Workspace |
| BUG-06 | JWKS URL `/auth/v1/keys` inválida | Eq2 | Alta | `/auth/v1/.well-known/jwks.json` | Workspace |
| BUG-07 | `confirmar` inventario deshabilitado | Eq4 | Media | Env var faltante en Render | Pendiente Eq4 |

**Regresión:** Todos los bugs corregidos fueron re-probados después del fix → sin regresiones detectadas.
