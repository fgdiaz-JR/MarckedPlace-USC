# Guión de Presentación — Equipo 1: Órdenes y Envíos
## Marketplace USC · ordenes-thaliana.onrender.com

---

## 1. ¿Qué hace este módulo y por qué existe?

Toda compra en el Marketplace necesita una **orden**: un documento digital que registra qué se compró, cuánto costó, quién lo compró, a dónde se envía y en qué estado está. Sin este módulo, el dinero se movería sin que hubiera un registro estructurado de la transacción.

El Equipo 1 es responsable de **tres áreas de negocio distintas** que están íntimamente relacionadas:

1. **El pedido en sí:** creación, actualización de estado, historial.
2. **La logística:** zonas de cobertura, opciones de envío, tarifas por peso, transportadoras.
3. **El comprador:** sus direcciones de entrega, con soporte para múltiples direcciones y una predeterminada.

Estas tres áreas se combinan porque la **cotización del envío** depende de la dirección del comprador, y la **creación de la orden** requiere que ya exista una cotización de envío aprobada.

---

## 2. Tecnología y por qué

El módulo está construido en **FastAPI (Python)**. Se escogió porque:
- FastAPI genera automáticamente documentación Swagger en `/docs`
- Usa tipado con Pydantic, lo que previene errores de datos en tiempo de ejecución
- Es asíncrono por naturaleza, ideal para microservicios que esperan respuestas de otros servicios

Desplegado en **Render** con start command `uvicorn main:app --host 0.0.0.0 --port 10000`.

---

## 3. Cómo funciona por dentro — Flujo detallado

### 3.1 Cotización de envío (antes de crear la orden)

```
El comprador tiene ítems en el carrito y una dirección destino.
      ↓
POST /api/envios/cotizaciones
{
  "ciudad_destino": "Cali",
  "municipio_codigo": "76001",
  "departamento_destino": "Valle del Cauca",
  "items": [{"producto_id": "uuid", "cantidad": 2, "precio_unitario": 50000}]
}
      ↓
El módulo:
  1. Busca la zona correspondiente al municipio (tabla de zonas DIVIPOLA)
  2. Verifica qué opciones de envío están activas para esa zona
  3. Calcula el peso total de los ítems
  4. Busca la tarifa correspondiente al rango de peso
  5. Devuelve las opciones disponibles con precio por opción
```

**Por qué DIVIPOLA:** Es el estándar oficial del DANE para municipios colombianos. Usar códigos oficiales permite integrar con APIs de transportadoras reales (Coordinadora, Servientrega) que también usan estos códigos.

**Por qué prevenir rangos de peso superpuestos:** Si existe una tarifa para 0-5kg y otra para 3-8kg, hay ambigüedad para un paquete de 4kg. La validación en base de datos previene este escenario antes de que cause cobros incorrectos.

### 3.2 Creación de la orden

```
POST /api/ordenes
{
  "comprador_id": "uuid",
  "vendedor_id": "uuid",
  "direccion_id": "uuid",  ← dirección previamente guardada
  "items": [
    {"producto_id": "uuid", "nombre_producto": "X", "cantidad": 2, "precio_unitario": 50000}
  ]
}
      ↓
El módulo:
  1. Valida que el comprador exista (Supabase Auth)
  2. Verifica que tenga una dirección asignada
  3. Calcula subtotal, impuestos y costo de envío
  4. Crea la orden en estado PENDIENTE_PAGO
  5. Devuelve el orden_id para que el Frontend lo pase a Pagos
```

### 3.3 Actualización de estado

Los estados siguen un flujo unidireccional con excepciones controladas:

```
PENDIENTE_PAGO
     ↓ (Equipo 2 confirma pago)
CONFIRMADA
     ↓ (vendedor prepara el pedido)
EN_PREPARACION
     ↓ (transportadora recoge)
ENVIADA
     ↓ (entrega física)
ENTREGADA
     ↑
CANCELADA ← desde cualquier estado antes de ENVIADA
```

**Por qué unidireccional:** Evita que una orden entregada vuelva a estado pendiente de pago por error. Cada transición de estado tiene validación explícita.

---

## 4. Gestión de direcciones del comprador

El comprador puede tener múltiples direcciones guardadas (casa, trabajo, familiar). Las reglas son:
- Solo puede haber **una dirección predeterminada** a la vez
- Al marcar una nueva como predeterminada, la anterior se desmarca automáticamente
- Se requiere municipio en código DIVIPOLA para poder cotizar el envío

**Por qué obligar el municipio antes de cotizar:** Sin el municipio oficial, no es posible determinar la zona de cobertura ni aplicar la tarifa correcta. Aceptar texto libre ("Cali Centro") introduciría ambigüedad inaceptable.

---

## 5. Interconexiones con otros módulos

```
← FRONTEND llama a Equipo 1:
   POST /api/envios/cotizaciones  → al entrar al checkout
   POST /api/ordenes              → al confirmar el pago
   GET  /api/ordenes              → para listar historial en orders.html
   GET  /api/ordenes/{id}/rastreo → para ver guía en tracking.html

← EQUIPO 2 (Pagos) llama a Equipo 1:
   GET  /api/ordenes/{id}         → verificar que la orden existe antes de cobrar
   PUT  /api/ordenes/{id}/estado  → marcar PAGADO (pago aprobado)
   PUT  /api/ordenes/{id}/estado  → marcar CANCELADO (pago fallido)

→ Equipo 1 llama a EQUIPO 4 (Inventario):
   POST /api/inventario/reservar  → reservar stock al crear la orden

→ Equipo 1 llama a MÓDULO 3 (Notificaciones):
   POST /api/notificaciones       → notificar al comprador sobre su orden
```

---

## 6. Variables de entorno necesarias

```env
SUPABASE_URL       = https://xmrlazemifmepyahqsrz.supabase.co
SUPABASE_KEY       = (service_role key — solo en servidor, nunca en frontend)
URL_INVENTARIO     = https://marketplace-equipo4.onrender.com
URL_NOTIFICACIONES = https://marketplace-usc-notificaciones.onrender.com
URL_SEGUIMIENTO    = https://marketplace-usc-seguimiento.onrender.com
URL_CONTABILIDAD   = https://marketplace-usc-contabilidad.onrender.com
URL_CATALOGO       = https://marketplace-usc-catalogo.onrender.com
```

**Por qué service_role solo en el servidor:** La service_role key de Supabase omite las políticas de seguridad (RLS). Si se expone en el frontend, cualquier usuario podría leer o modificar cualquier dato de la base de datos sin restricciones.

---

## 7. Endpoints de producción

| Endpoint | URL completa |
|----------|-------------|
| Health | https://ordenes-thaliana.onrender.com/api/health |
| Docs Swagger | https://ordenes-thaliana.onrender.com/docs |
| Crear orden | POST https://ordenes-thaliana.onrender.com/api/ordenes |
| Cotizar envío | POST https://ordenes-thaliana.onrender.com/api/envios/cotizaciones |
