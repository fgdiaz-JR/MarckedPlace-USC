# Guión de Presentación — Frontend Principal
## Marketplace USC · Por qué REST API y por qué se unifican aquí

---

## 1. ¿Por qué se escogió una arquitectura de microservicios REST?

### El problema que resuelve

En un proyecto académico con 7 equipos trabajando simultáneamente, la mayor amenaza es el **acoplamiento**: si un equipo cambia su código interno, todos los demás se rompen. La solución clásica de ingeniería de software es separar las responsabilidades en servicios independientes que se comunican por contratos bien definidos.

Elegimos **REST API sobre HTTP/JSON** por tres razones concretas:

1. **Lenguaje universal:** Cualquier lenguaje (Python, JavaScript, Java) puede hacer una petición HTTP. No importa con qué tecnología construyó su módulo cada equipo — todos hablan el mismo protocolo.

2. **Contrato explícito:** Cada endpoint tiene una URL, un método (GET/POST/PUT) y un esquema JSON. Eso es un contrato que se puede probar con Postman, curl o el navegador sin necesidad de instalar nada del equipo que lo construyó.

3. **Despliegue independiente:** Cada microservicio vive en su propio servidor en Render. Si el Equipo 2 (Pagos) tiene un bug y necesita redesplegar, los otros 6 servicios siguen funcionando. No hay un único punto de fallo.

### Por qué el Frontend es el orquestador

La alternativa habría sido que los backends se llamaran entre sí directamente (arquitectura orientada a eventos o coreografía). Sin embargo, con 7 equipos y niveles de experiencia distintos, eso introduce dependencias circulares difíciles de depurar. 

El Frontend actúa como **director de orquesta**: conoce la secuencia del flujo de negocio y coordina cada llamada en el orden correcto. Si una llamada falla, el Frontend puede mostrar un error al usuario en lugar de dejar el sistema en un estado inconsistente silencioso.

---

## 2. Arquitectura general

```
                    ┌─────────────────────────────────────┐
                    │         FRONTEND (Vercel)            │
                    │   HTML + CSS + JavaScript puro       │
                    │   https://marcketplace-usc.vercel.app│
                    └─────────────┬───────────────────────┘
                                  │
              ┌───────────────────┼───────────────────────┐
              │                   │                       │
    ┌─────────▼──────┐  ┌────────▼───────┐  ┌────────────▼──────┐
    │  Supabase Auth  │  │   config.js    │  │   CartStore       │
    │  JWT + Roles    │  │  7 URLs        │  │   localStorage    │
    └────────────────┘  └────────────────┘  └───────────────────┘
                                  │
         ┌────────────────────────┼────────────────────────┐
         │          │             │          │              │
    ┌────▼───┐ ┌────▼───┐ ┌──────▼──┐ ┌────▼────┐ ┌──────▼──┐
    │ Eq 1   │ │ Eq 2   │ │  M3     │ │  Eq 4   │ │  M5     │
    │Órdenes │ │ Pagos  │ │Notif.   │ │Inventar.│ │Seguim.  │
    └────────┘ └────────┘ └─────────┘ └─────────┘ └─────────┘
         │                                    │
    ┌────▼───┐                           ┌────▼────┐
    │  M6    │                           │  Eq 7   │
    │Contab. │                           │Catálogo │
    └────────┘                           └─────────┘
```

---

## 3. El archivo `config.js` — Por qué existe

En lugar de escribir `https://ordenes-thaliana.onrender.com` en 20 lugares distintos del código, existe un único archivo de configuración centralizado:

```javascript
const CONFIG = {
  services: {
    orders:        "https://ordenes-thaliana.onrender.com/api",
    payments:      "https://marketplace-usc-pagos-staging.onrender.com/api",
    notifications: "https://marketplace-usc-notificaciones.onrender.com/api",
    inventory:     "https://marketplace-equipo4.onrender.com/api",
    tracking:      "https://marketplace-usc-seguimiento.onrender.com/api",
    accounting:    "https://marketplace-usc-contabilidad.onrender.com/api",
    catalog:       "https://marketplace-usc-catalogo.onrender.com/api"
  },
  business: {
    platformCommissionRate: 0.05,  // 5% sobre subtotal
    freeShippingThreshold:  200000, // $200.000 COP
    standardShippingCost:   15000,  // $15.000 COP
    escrowReleaseHours:     72      // horas antes de liberar al vendedor
  }
}
```

**Principio de diseño:** "Un solo lugar de verdad" (Single Source of Truth). Cuando el Equipo 2 cambia de servidor, solo se modifica una línea en este archivo y toda la plataforma lo refleja automáticamente.

---

## 4. Flujo completo de una compra (lo que ocurre al hacer clic en "Pagar")

```
PASO 1 — Exploración
  catalog.html consulta GET /api/productos (Eq4)
  → Fallback: GET /api/catalogo (Eq7)
  → Fallback: Supabase directo
  El usuario ve el catálogo con precios, fotos y stock.

PASO 2 — Selección y carrito
  El usuario agrega ítems al carrito.
  El carrito vive en localStorage (no necesita servidor).
  Esto permite que funcione aunque un backend esté caído.

PASO 3 — Checkout
  checkout.html lee el carrito y calcula:
  - Subtotal de productos
  - IVA 19%
  - Envío ($0 si subtotal ≥ $200.000, sino $15.000)
  - Total = subtotal + IVA + envío
  - Comisión 5% (calculada sobre subtotal, mostrada internamente)

PASO 4 — Pago y creación de orden
  Al hacer clic en "Pagar":
  a) Crea la orden en ord_pedidos (Supabase ← Equipo 1)
  b) Registra el pago en pag_transacciones (Supabase ← Equipo 2)
  c) Crea retención Escrow en M6 Contabilidad
     → monto_subtotal (base del 5%)
     → monto_envio (separado, no paga comisión)
     → monto_bruto (total completo retenido)
  d) Crea seguimiento en M5 con guía automática
  e) Envía notificación al comprador vía M3

PASO 5 — Confirmación
  Redirige a orders.html con la orden recién creada.
  El comprador puede ver estado, número de guía y comprobante.
```

---

## 5. Seguridad JWT — Por qué está donde está

Supabase emite un token JWT al hacer login. Este token viaja en el header `Authorization: Bearer <token>` en cada petición a los backends.

**Decisión de diseño crítica:** El rol del usuario se lee de `app_metadata.role`, NO de `user_metadata.role`.

¿Por qué importa? Porque `user_metadata` puede ser modificado por el propio usuario desde el cliente. `app_metadata` solo puede ser modificado por el service_role (el servidor). Un usuario malicioso podría escribir `user_metadata.role = "ADMIN"` desde la consola del navegador. Con `app_metadata` eso es imposible.

---

## 6. Páginas y responsabilidades

| Página | Módulo principal | Por qué así |
|--------|-----------------|-------------|
| `login.html` | Supabase Auth | Auth centralizado, no cada equipo gestiona sus propios usuarios |
| `catalog.html` | Eq4 → Eq7 → Supabase | Sistema de fallback para alta disponibilidad |
| `cart.html` | localStorage | No requiere servidor, funciona offline |
| `checkout.html` | Eq1+Eq2+M3+M5+M6 | Orquesta todo el flujo transaccional |
| `orders.html` | Eq1 (Supabase) | Lee el historial directo desde la BD |
| `tracking.html` | M5 Seguimiento | Muestra estados en tiempo real |
| `notifications.html` | M3 Notificaciones | Centro de avisos del usuario |
| `admin-accounting.html` | M6 Contabilidad | Panel protegido por rol ADMIN |

---

## 7. Por qué HTML/CSS/JS puro (sin React, Angular ni Vue)

1. **Curva de aprendizaje cero:** Todos los integrantes del equipo conocen HTML y JS. Un framework habría requerido semanas de aprendizaje.
2. **Sin build step:** Se sube directamente a GitHub Pages o Vercel sin compilar nada.
3. **Transparencia:** El código fuente es exactamente lo que se ejecuta. Fácil de auditar y depurar.
4. **Suficiente para el scope:** El proyecto tiene 10 páginas. Un framework estaría sobredimensionado.

---

## 8. URLs de producción

| Componente | URL |
|------------|-----|
| Frontend (Vercel) | https://marcketplace-usc.vercel.app |
| Frontend (GitHub Pages) | https://fgdiaz-jr.github.io/MarckedPlace-USC/login.html |
| Repositorio GitHub | https://github.com/fgdiaz-JR/MarckedPlace-USC |
