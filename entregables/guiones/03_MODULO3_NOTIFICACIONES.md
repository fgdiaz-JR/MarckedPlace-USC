# Guión de Presentación — Módulo 3: Notificaciones
## Marketplace USC · Desarrollado por Equipo 6

---

## 1. ¿Qué hace este módulo y por qué existe?

En un marketplace con múltiples actores (comprador, vendedor, administrador) y múltiples eventos (pagos, envíos, PQRs), cada actor necesita saber qué ocurrió y cuándo. Sin un sistema centralizado de notificaciones, cada módulo tendría que implementar su propio mecanismo de avisos, lo que generaría duplicación de código, inconsistencia en el formato de los mensajes y dificultad para mantener un historial.

El Módulo 3 resuelve esto siendo el **único punto de salida** de todos los avisos del sistema. Cualquier módulo que quiera notificar a un usuario simplemente hace un `POST /api/notificaciones` con el mensaje. El Módulo 3 lo almacena, lo clasifica y lo expone al frontend.

**¿Por qué no usar emails o push notifications?**
En el contexto académico, el alcance se limita a notificaciones en la aplicación (in-app). La arquitectura está diseñada para que agregar email (mediante SendGrid) o push (mediante Firebase Cloud Messaging) sea una extensión del mismo servicio sin cambiar la API pública.

---

## 2. Tecnología y diseño

Construido en **FastAPI + Supabase**. La base de datos `notif_mensajes` almacena cada notificación con:
- `usuario_id` — a quién va dirigida
- `tipo` — categoría del evento (enum estricto)
- `titulo` — texto corto para el badge/lista
- `mensaje` — descripción detallada del evento
- `referencia_id` — ID del pedido u objeto relacionado
- `leido` — booleano para el badge de no leídas
- `creado_en` — timestamp para ordenar cronológicamente

El uso de un **enum estricto** para `tipo` es una decisión de diseño intencional: evita que un módulo envíe un tipo mal escrito como `"pago_aprovado"` que el frontend no sabría cómo mostrar.

---

## 3. Cómo funciona por dentro

### Crear una notificación

```
POST /api/notificaciones
{
  "usuario_id": "uuid-del-destinatario",
  "tipo": "PAGO_APROBADO",
  "titulo": "¡Tu pago fue aprobado!",
  "mensaje": "Tu orden USC-123456 por $215.000 fue confirmada exitosamente.",
  "referencia_id": "uuid-de-la-orden"
}
      ↓
El módulo valida que el tipo esté en el enum permitido.
Inserta en Supabase tabla notif_mensajes con leido=false.
Devuelve el objeto completo con id y creado_en.
```

### Consultar notificaciones (el frontend las carga al iniciar sesión)

```
GET /api/notificaciones/usuario/{usuario_id}?limit=50&solo_no_leidas=false
      ↓
Devuelve lista ordenada por creado_en DESC
```

### Badge de no leídas (el número rojo en la campana del header)

```
GET /api/notificaciones/usuario/{usuario_id}/no-leidas/conteo
      ↓
{ "usuario_id": "...", "no_leidas": 3 }
      ↓
El frontend actualiza el badge en el header cada 30 segundos
```

### Marcar como leída (al hacer clic en la notificación)

```
PUT /api/notificaciones/{notificacion_id}/leer
      ↓
Actualiza leido=true y leido_en=timestamp_actual
Devuelve el objeto actualizado
```

---

## 4. Tipos de eventos soportados y quién los genera

| Tipo | Generado por | Destinatario |
|------|-------------|-------------|
| `ORDEN_CREADA` | Frontend (checkout) | Comprador |
| `PAGO_APROBADO` | Equipo 2 (Pagos) | Comprador + Vendedor |
| `PAGO_RECHAZADO` | Equipo 2 (Pagos) | Comprador |
| `ENVIO_EN_TRANSITO` | M5 (Seguimiento) — automático | Comprador |
| `ENVIO_ENTREGADO` | M5 (Seguimiento) — automático | Comprador |
| `ESCROW_LIBERADO` | M6 (Contabilidad) | Vendedor |
| `INCIDENCIA_PQR` | M5 (Seguimiento) | Comprador + Vendedor |
| `STOCK_BAJO` | Eq4 (Inventario) | Vendedor |
| `DEVOLUCION_SOLICITADA` | Eq2 / Eq1 | Vendedor + Admin |
| `REEMBOLSO_PROCESADO` | M6 (Contabilidad) | Comprador |
| `SISTEMA_INFO` | Cualquier módulo | Cualquier usuario |

---

## 5. Interconexiones

```
← RECIBE llamadas de todos los módulos:
  Equipo 1, Equipo 2, Módulo 5, Módulo 6, Equipo 4

→ EXPONE datos al FRONTEND:
  GET /api/notificaciones/usuario/{id}      → página notifications.html
  GET /api/.../no-leidas/conteo             → badge del header en todas las páginas
  PUT /api/notificaciones/{id}/leer         → interacción del usuario
```

**Nótese:** El Módulo 3 es el único que NO llama a otros módulos. Es un servicio receptor puro. Esto evita dependencias circulares y hace que sea el módulo más fácil de desplegar y depurar de todo el sistema.

---

## 6. Base de datos y URL

- **Supabase:** `xmrlazemifmepyahqsrz.supabase.co` — tabla `notif_mensajes`
- **API:** https://marketplace-usc-notificaciones.onrender.com
- **Docs:** https://marketplace-usc-notificaciones.onrender.com/docs
- **Health:** https://marketplace-usc-notificaciones.onrender.com/health → `{"status":"healthy"}`
