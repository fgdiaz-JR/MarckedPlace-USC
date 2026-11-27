# Guión de Presentación — Equipo 4: Inventario y Carrito
## Marketplace USC · marketplace-equipo4.onrender.com

---

## 1. ¿Qué hace este módulo y por qué existe?

El inventario es el corazón operativo de cualquier tienda. Sin él, un producto podría venderse 10 veces aunque solo haya 2 unidades disponibles. Este módulo resuelve el problema de la **sobreasignación de stock**: garantiza que en ningún momento se confirme la venta de más unidades de las que realmente existen.

El Equipo 4 gestiona dos preocupaciones distintas pero dependientes:

1. **Inventario:** cuántas unidades hay disponibles, se pueden reservar y se confirman.
2. **Catálogo de productos:** qué productos existen, cuánto cuestan, cómo se ven.
3. **Carrito:** los ítems que un usuario tiene seleccionados pero aún no ha pagado.

Están en el mismo módulo porque la validación del carrito requiere consultar el inventario en tiempo real, y el catálogo es la fuente de verdad del precio y los datos del producto.

---

## 2. El problema de la reserva de stock — Por qué es necesaria

Imagine dos compradores que simultáneamente agregan el último par de zapatos al carrito y hacen clic en "Pagar" al mismo tiempo. Sin un mecanismo de reserva:

1. Ambos pagan exitosamente
2. El sistema descuenta el stock dos veces
3. El vendedor solo tiene un par pero tiene dos órdenes confirmadas

La solución es el **ciclo de reserva en dos fases**:

```
FASE 1 — RESERVAR (antes del pago)
  POST /api/inventario/reservar
  { referencia_id: "uuid-orden", items: [{producto_id, cantidad}] }
  → El stock queda bloqueado temporalmente para esta orden
  → Otros compradores ya no pueden ver esas unidades como disponibles

FASE 2A — CONFIRMAR (pago aprobado)
  POST /api/inventario/confirmar/{referencia_id}
  → La reserva se convierte en descuento definitivo del stock

FASE 2B — LIBERAR (pago fallido o cancelación)
  POST /api/inventario/liberar/{referencia_id}
  → Las unidades reservadas vuelven al stock disponible
  → Otro comprador puede adquirirlas
```

**Por qué usar un `referencia_id` en lugar del `orden_id` directamente:**
En el momento de la reserva, la orden puede no existir todavía en la base de datos del Equipo 1. El `referencia_id` es un UUID generado por el Frontend que actúa como enlace entre la reserva de inventario y la orden, independientemente del orden en que se creen.

---

## 3. Gestión del catálogo

Los productos tienen:
- `id` (UUID único)
- `nombre`, `descripcion`, `precio`
- `imagen_url` (URL de la imagen en almacenamiento)
- `categoria` (para filtrado en el catálogo del frontend)
- `stock_actual` (unidades disponibles)
- `vendedor_id` (a quién pertenece)

El endpoint `GET /api/productos` es el que el Frontend consume para renderizar el catálogo. Devuelve todos los productos con stock > 0 por defecto.

**Por qué el precio está en Inventario y no en Catálogo (Equipo 7):**
Porque el precio impacta directamente el cálculo del stock valorizado y la cotización del envío. Tener dos fuentes de precio (Eq4 e Eq7) habría creado inconsistencias. Equipo 7 sincroniza desde Equipo 4, no al revés.

---

## 4. Carrito con validación en tiempo real

El carrito no es simplemente un array de ítems: cada vez que el usuario modifica la cantidad, el módulo valida contra el stock actual.

```
POST /api/carrito/validar
{ items: [{producto_id, cantidad}] }
      ↓
Para cada ítem:
  - Verifica que el producto existe
  - Verifica que el stock actual >= cantidad solicitada
  - Devuelve precio actualizado (por si cambió desde que se agregó)
      ↓
{ valido: true/false, items: [...con stock y precio actual] }
```

Esto previene el escenario donde un usuario tiene un producto en el carrito desde hace 2 horas y en ese tiempo se agotó o cambió de precio.

---

## 5. Movimientos de inventario

Cada cambio en el stock genera un **movimiento** con tipo y razón:

| Tipo | Cuándo |
|------|--------|
| `ENTRADA` | El vendedor repone stock |
| `RESERVA` | Se reserva para una orden |
| `CONFIRMACION` | Reserva convertida en venta definitiva |
| `LIBERACION` | Reserva revertida por pago fallido |
| `AJUSTE` | Corrección manual por diferencia de inventario |

Este historial permite auditar exactamente qué pasó con cada unidad del inventario, igual que un libro contable pero para stock físico.

---

## 6. Alertas de stock bajo

```
GET /api/inventario/stock-bajo
      ↓
Devuelve productos con stock_actual <= umbral_minimo (configurable)
      ↓
El módulo notifica al vendedor vía:
POST https://marketplace-usc-notificaciones.onrender.com/api/notificaciones
{ tipo: "STOCK_BAJO", usuario_id: vendedor_id, ... }
```

---

## 7. Interconexiones

```
← FRONTEND llama a Equipo 4:
   GET  /api/productos           → catálogo en catalog.html
   POST /api/carrito/validar     → validar antes del checkout
   POST /api/inventario/reservar → al iniciar el pago

← EQUIPO 2 llama a Equipo 4:
   POST /api/inventario/confirmar/{ref}  → pago aprobado
   POST /api/inventario/liberar/{ref}    → pago fallido

→ Equipo 4 llama a MÓDULO 3:
   POST /api/notificaciones → alerta de stock bajo al vendedor

← EQUIPO 7 sincroniza desde Equipo 4:
   GET /api/productos → para poblar el catálogo del Eq7
```

---

## 8. URL de producción

- **API:** https://marketplace-equipo4.onrender.com
- **Docs:** https://marketplace-equipo4.onrender.com/docs
- **Health:** https://marketplace-equipo4.onrender.com/health → `{"status":"healthy"}`
