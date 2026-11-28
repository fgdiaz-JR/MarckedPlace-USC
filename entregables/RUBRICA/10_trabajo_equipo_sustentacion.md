# Trabajo en Equipo, Integración Interequipos y Sustentación
**Proyecto:** MarcketPlace USC | **Criterios:** Trabajo en Equipo (10 pts) + Sustentación (15 pts)

---

## Acuerdos de Contrato Interequipos

### Contrato M5 Seguimiento ↔ Equipo 2 (Pagos)

**Versión:** v1.0 | **Fecha acuerdo:** Sprint 2

```
Proveedor: M5 Seguimiento
Consumidor: Equipo 2 Pagos
Endpoint acordado: PATCH /api/seguimiento/{orden_id}/estado
Auth: Bearer JWT (service-to-service)
Request body: { "estado": "EN_CAMINO", "observacion": "Pago confirmado" }
Response 200: { "id": "uuid", "estado": "EN_CAMINO", "updated_at": "..." }
Response 400: { "detail": "Estado inválido..." }
Response 404: { "detail": "Seguimiento no encontrado" }

CORRECCIÓN APLICADA (Eq2): URL cambiada de /api/seguimientos/ a /api/seguimiento/
Archivo: backend/src/adapters/http/marketplace-integrations.js línea 115
```

### Contrato M6 Contabilidad ↔ Equipo 1 (Órdenes)

**Versión:** v1.1 | **Fecha acuerdo:** Sprint 2

```
Proveedor: M6 Contabilidad
Consumidor: Equipo 1 Órdenes
Endpoint acordado: POST /api/contabilidad/transaccion
Auth: Bearer JWT (service-to-service)
Request body:
{
  "orden_id": "uuid",
  "vendedor_id": "uuid",
  "monto_subtotal": 150000,   ← CAMPO CORRECTO (no monto_bruto)
  "monto_envio": 15000,
  "monto_total": 165000,
  "metodo_pago": "PSE",
  "tipo": "VENTA"
}
Response 201: { "id": "uuid", "comision": 7500, "estado_escrow": "RETENIDO" }

CORRECCIÓN APLICADA (Eq1): main.py línea 644
  ANTES: "monto_bruto": float(order["total"])
  AHORA: "monto_subtotal": float(order["subtotal"])
```

### Contrato Eq7 Catálogo ↔ Frontend

```
Proveedor: Equipo 7 Catálogo
Consumidor: Frontend (index.html, catalogo.html)
Endpoint: GET /api/catalogo
Auth: Pública (sin JWT para listado general)
Response 200: [
  {
    "id": "uuid",
    "nombre": "Laptop Gaming",
    "precio": 2500000,
    "descripcion": "...",
    "imagen_url": "https://...",
    "vendedor_id": "uuid",
    "stock": 5,
    "categoria": "Electrónica"
  }
]
Ruta validada: /api/catalogo (NO /api/productos)
```

---

## Registro de Comunicación Interequipos

### Comunicado a Equipo 1 — Enviado Sprint 2

> Hola Equipo 1 — detectamos que en `main.py` línea 644 el campo enviado a M6 es `"monto_bruto"` pero M6 espera `"monto_subtotal"`. Ya corregimos el archivo en nuestra copia. Cambio necesario:
>
> ```python
> # ANTES
> "monto_bruto": float(order["total"])
> # AHORA  
> "monto_subtotal": float(order["subtotal"])
> ```
>
> También actualizamos tu `.env` con `JWKS_URL`, `JWT_ISSUER`, `JWT_AUDIENCE`, `URL_CATALOGO` y vars de envío. Te enviamos la copia del archivo corregido — solo haz push.

### Comunicado a Equipo 2 — Enviado Sprint 2

> Hola Equipo 2 — encontramos 3 problemas en su integración:
>
> 1. **marketplace-integrations.js línea 115:** URL de seguimiento incorrecta
>    - ANTES: `/api/seguimientos/${orderId}`
>    - AHORA: `/api/seguimiento/${orderId}/estado`
>
> 2. **render.yaml:** JWKS URL incorrecta
>    - ANTES: `.../auth/v1/keys`
>    - AHORA: `.../auth/v1/.well-known/jwks.json`
>
> 3. **backend/.env:** Archivo no existía — lo creamos completo. Solo deben completar 3 credenciales PG en el Dashboard de Render: `DB_HOST`, `DB_PASSWORD`, `DB_DATABASE`
>
> Les enviamos los 3 archivos corregidos.

### Comunicado a Equipo 4 — Enviado Sprint 3

> Hola Equipo 4 — el endpoint `POST /api/inventario/confirmar/{id}` retorna HTTP 503 con mensaje `"Confirmación deshabilitada: no hay verificador de pago configurado"`. Revisar variable de entorno del verificador de pago en su servicio de Render. También les pedimos cargar más productos en la BD de producción.

### Comunicado a Equipo 7 — Enviado Sprint 3

> Hola Equipo 7 — el endpoint `GET /api/catalogo` retorna array vacío `[]` en producción. Por favor carguen los datos en la BD de Supabase. Pueden usar el Table Editor de Supabase o ejecutar un script de seed. El health check responde 200 correctamente.

---

## Bloqueos Registrados y Responsables

| Bloqueo | Equipo afectado | Equipo causante | Fecha | Resolución |
|---------|-----------------|-----------------|-------|------------|
| JWKS URL incorrecta | Eq2 (autenticación falló) | Eq2 (config interna) | Sprint 1 | Fix aplicado por nuestro equipo |
| URL seguimiento errónea | Eq2 → M5 | Eq2 (config interna) | Sprint 2 | Fix aplicado por nuestro equipo |
| monto_bruto incorrecto | M6 (registro fallaba) | Eq1 | Sprint 2 | Fix aplicado + notificado a Eq1 |
| .env faltante | Eq2 (no arrancaba local) | Eq2 | Sprint 2 | .env creado por nuestro equipo |
| /confirmar 503 | Eq4 | Eq4 (env var) | Sprint 3 | Comunicado a Eq4, pendiente |
| Catálogo vacío | Frontend | Eq7 (BD vacía) | Sprint 3 | Comunicado a Eq7, pendiente |

---

## Guión de Sustentación — Preguntas Técnicas

### Dominio Técnico Individual — M5 Seguimiento

**P: ¿Por qué usaron Supabase y no PostgreSQL directo?**  
R: Supabase nos da PostgreSQL + API REST + autenticación + RLS en un solo servicio. Para un proyecto académico con 7 equipos, centralizar la identidad en Supabase simplifica la validación de JWT: todos usan el mismo JWKS URL. El costo es cero en el plan free.

**P: ¿Qué bug tuvieron en M5 y cómo lo resolvieron?**  
R: El endpoint `GET /api/seguimiento/comprador/{id}` retornaba HTTP 500. La causa era `.order("created_at", desc=True)` que PostgREST de Supabase rechaza con ese formato. El fix fue eliminar el `.order()` y añadir un bloque `try/except` para retornar array vacío en caso de error. Fix en commit `998dc8d`.

**P: ¿Cómo aseguran que un comprador no pueda ver seguimientos de otro?**  
R: Dos capas: (1) Row Level Security en Supabase con policy `auth.uid() = comprador_id` y (2) el backend valida el JWT y extrae el `sub` (user ID), luego filtra explícitamente por `comprador_id = user_id` en la query.

**P: ¿Por qué el rol viene de `app_metadata` y no de `user_metadata`?**  
R: `user_metadata` puede ser modificado por el propio usuario desde el frontend usando la API de Supabase. `app_metadata` solo puede ser modificado por el service role (backend/admin). Si usáramos `user_metadata`, cualquier usuario podría auto-asignarse rol de admin.

**P: ¿Qué es el escrow de 72 horas en M6?**  
R: Cuando se marca una orden como ENTREGADO en M5, M6 retiene los fondos del vendedor durante 72 horas. Esto protege al comprador en caso de disputa (el producto no llegó, llegó dañado, etc.). Tras las 72h sin disputa, `liberar_escrow_auto()` cambia el estado a LIBERADO.

**P: Expliquen el patrón hexagonal en M5.**  
R: El dominio (`services.py`) solo conoce objetos `Seguimiento` y reglas de negocio (estados válidos, transiciones). No importa FastAPI ni Supabase. El adaptador de entrada (`routes.py`) convierte HTTP → objetos de dominio. El adaptador de salida (`supabase_repo.py`) convierte objetos de dominio → filas SQL. Si mañana cambiamos Supabase por MongoDB, solo cambia el adaptador, no el dominio.

**P: ¿Cómo manejan la comunicación entre M5 y M3?**  
R: Cuando M5 actualiza el estado a `ENTREGADO`, el servicio de seguimiento hace un HTTP POST interno a `URL_NOTIFICACIONES/api/notificaciones/` con el `usuario_id` del comprador y `tipo: ENTREGA_COMPLETADA`. Esta URL viene de variable de entorno, no hardcodeada. Si M3 no está disponible, M5 registra el error en log pero no falla — la notificación es un efecto secundario no bloqueante.

**P: ¿Qué pasaría si Render reinicia el servicio?**  
R: Render hace health check a `/health` cada 30 segundos. Si el servicio no responde, lo reinicia automáticamente. Nuestros servicios son stateless — toda la persistencia está en Supabase, así que un reinicio no pierde datos. El arranque es en segundos (Python + uvicorn).

---

## Demo Funcional — Flujo de Sustentación

**Responsabilidad del equipo (módulos propios + frontend):**

1. **Abrir** `https://marcketplace-usc.vercel.app/login.html` — mostrar UI
2. **Login** con credenciales de comprador — mostrar token en localStorage
3. **Catálogo** — productos cargados desde Eq7 `GET /api/catalogo`
4. **Carrito** — añadir producto, ver subtotal, comisión 5%, envío
5. **Checkout** — crear orden en Eq1, procesar pago en Eq2
6. **Seguimiento** — mostrar estado `EN_CAMINO` desde M5
7. **Notificaciones** — badge con notificación `PAGO_RECIBIDO` desde M3
8. **Contabilidad** — mostrar transacción con `comision: 7500` en M6

**En Postman (casos de error):**
- Request sin JWT → 401
- Estado inválido PATCH seguimiento → 400 con mensaje descriptivo
- Rol insuficiente → 403

---

## Patrones de Diseño Aplicados

| Patrón | Dónde | Descripción |
|--------|-------|-------------|
| **Repository** | M3, M5, M6 | Abstrae el acceso a Supabase; el dominio llama `repo.guardar(obj)` sin saber SQL |
| **Strategy** | M6 Contabilidad | Diferentes estrategias de cálculo de envío: `EnvioGratis` vs `EnvioPago` |
| **Observer** | M5 → M3 | M5 notifica a M3 como "evento" al cambiar estado (ENTREGADO → ENTREGA_COMPLETADA) |
| **Facade** | config.js | Frontend expone una API unificada `getServiceUrl(name)` que oculta las 7 URLs |
| **Idempotency** | M6 | Registrar transacción con mismo `orden_id` retorna la existente, no duplica |
