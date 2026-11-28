# Gestión Ágil del Producto — Backlog y Sprints
**Proyecto:** MarcketPlace USC | **Criterio:** 10 puntos  
**Metodología:** Scrum adaptado — 3 Sprints de 2 semanas

---

## Product Backlog Priorizado (MoSCoW)

### MUST HAVE — Funcionalidad Core

| ID | Historia de Usuario | Módulo | Puntos | Sprint | Estado |
|----|---------------------|--------|--------|--------|--------|
| HU-01 | Como comprador quiero ver el catálogo de productos para decidir qué comprar | Frontend / Eq7 | 5 | 1 | ✅ DONE |
| HU-02 | Como comprador quiero añadir productos al carrito con cantidades | Frontend | 3 | 1 | ✅ DONE |
| HU-03 | Como comprador quiero realizar el pago de mi orden de forma segura | Frontend / Eq1 / Eq2 | 8 | 2 | ✅ DONE |
| HU-04 | Como comprador quiero rastrear el estado de mi pedido | Frontend / M5 | 5 | 2 | ✅ DONE |
| HU-05 | Como comprador quiero recibir notificaciones de cambios en mi orden | M3 | 5 | 2 | ✅ DONE |
| HU-06 | Como vendedor quiero que el sistema registre la comisión de cada venta | M6 | 8 | 2 | ✅ DONE |
| HU-07 | Como comprador quiero iniciar sesión de forma segura (JWT) | Frontend / Supabase | 5 | 1 | ✅ DONE |
| HU-08 | Como sistema quiero validar el stock antes de confirmar una orden | Eq4 | 5 | 2 | ⚠️ PARCIAL |
| HU-09 | Como vendedor quiero gestionar mi inventario de productos | Eq4 | 5 | 1 | ✅ DONE |

### SHOULD HAVE — Funcionalidad Importante

| ID | Historia de Usuario | Módulo | Puntos | Sprint | Estado |
|----|---------------------|--------|--------|--------|--------|
| HU-10 | Como comprador quiero ver el historial completo de mis pedidos | Frontend / Eq1 | 3 | 2 | ✅ DONE |
| HU-11 | Como vendedor quiero que los fondos se liberen 72h tras entrega (Escrow) | M6 | 5 | 3 | ✅ DONE |
| HU-12 | Como comprador quiero envío gratis por compras sobre $200.000 | Frontend / M6 | 3 | 2 | ✅ DONE |
| HU-13 | Como sistema quiero que las notificaciones se generen por eventos | M3 / M5 | 5 | 3 | ✅ DONE |
| HU-14 | Como admin quiero ver el reporte de transacciones contables | M6 | 3 | 3 | ✅ DONE |

### COULD HAVE — Mejoras Deseables

| ID | Historia de Usuario | Módulo | Puntos | Sprint | Estado |
|----|---------------------|--------|--------|--------|--------|
| HU-15 | Como comprador quiero pagar con múltiples métodos (PSE, tarjeta) | Eq2 | 5 | 3 | ✅ DONE |
| HU-16 | Como vendedor quiero recibir notificación de nueva orden | M3 | 2 | 3 | ✅ DONE |
| HU-17 | Como admin quiero ver métricas del dashboard | Frontend | 3 | 3 | ⚠️ PARCIAL |

### WON'T HAVE (this release)

| ID | Historia de Usuario | Razón |
|----|---------------------|-------|
| HU-18 | Sistema de reviews de productos | Fuera del alcance Sprint 3 |
| HU-19 | Chat entre comprador y vendedor | Complejidad alta, pospuesto |
| HU-20 | App móvil nativa | No requerido por rúbrica |

---

## Planificación por Sprint

### Sprint 1 — Fundación (Semana 1-2)
**Objetivo:** Infraestructura base + autenticación + catálogo funcional  
**Velocidad:** 26 puntos

| HU | Tarea | Responsable | Estado |
|----|-------|-------------|--------|
| HU-07 | Configurar Supabase Auth + login.html | M. Suárez | ✅ |
| HU-07 | Implementar JWKS validation en backends | M. Suárez | ✅ |
| HU-01 | Deploy Eq7 Catálogo en Render | Eq7 | ✅ |
| HU-01 | Frontend index.html consume /api/catalogo | M. Suárez | ✅ |
| HU-02 | Implementar carrito localStorage | M. Suárez | ✅ |
| HU-09 | Deploy Eq4 Inventario en Render | Eq4 | ✅ |
| — | Configurar config.js con URLs producción | M. Suárez | ✅ |
| — | Deploy Frontend en Vercel + GitHub Pages | M. Suárez | ✅ |

**Retrospectiva Sprint 1:**
- ✅ Funciona login con Supabase
- ✅ Catálogo visible en frontend
- ⚠️ Impedimento: Eq4 sin datos en BD producción (resuelto en Sprint 2)
- ⚠️ Impedimento: JWKS URL errónea en Eq2 (resuelto en Sprint 2)

---

### Sprint 2 — Integración Core (Semana 3-4)
**Objetivo:** Flujo de compra completo + seguimiento + notificaciones  
**Velocidad:** 39 puntos

| HU | Tarea | Responsable | Estado |
|----|-------|-------------|--------|
| HU-03 | Checkout.html + integración Eq1 Órdenes | M. Suárez | ✅ |
| HU-03 | Integración Eq2 Pagos en checkout | M. Suárez | ✅ |
| HU-04 | M5 Seguimiento — CRUD endpoints | M. Suárez | ✅ |
| HU-04 | Frontend seguimiento.html | M. Suárez | ✅ |
| HU-05 | M3 Notificaciones — CRUD + badge navbar | M. Suárez | ✅ |
| HU-06 | M6 Contabilidad — POST transaccion | M. Suárez | ✅ |
| HU-06 | Fix comisión 5% sobre subtotal (no total) | M. Suárez | ✅ |
| HU-12 | Lógica envío gratis ≥ $200.000 | M. Suárez | ✅ |
| — | Fix Bug BUG-01: HTTP 500 en M5 seguimiento | M. Suárez | ✅ |
| — | Fix Bug BUG-02: IndentationError M6 | M. Suárez | ✅ |
| — | Fix Bug BUG-04: monto_bruto → monto_subtotal Eq1 | M. Suárez | ✅ |
| — | Fix Bug BUG-05/06: URL seguimiento y JWKS Eq2 | M. Suárez | ✅ |

**Retrospectiva Sprint 2:**
- ✅ Flujo checkout funcionando end-to-end
- ✅ M5, M3, M6 deployados y saludables en Render
- ⚠️ Impedimento: Eq4 /confirmar retorna 503 (env var faltante — comunicado a Eq4)
- ⚠️ Impedimento: Eq7 BD vacía en producción (comunicado a Eq7)

---

### Sprint 3 — Calidad y Entregables (Semana 5-6)
**Objetivo:** Escrow, pruebas, documentación y entregables rúbrica  
**Velocidad:** 28 puntos

| HU | Tarea | Responsable | Estado |
|----|-------|-------------|--------|
| HU-11 | Escrow 72h en M6 — liberar_escrow_auto() | M. Suárez | ✅ |
| HU-13 | M5 llama M3 al cambiar estado a ENTREGADO | M. Suárez | ✅ |
| HU-14 | Endpoint admin listado transacciones M6 | M. Suárez | ✅ |
| HU-15 | Validar múltiples métodos pago Eq2 | Eq2 | ✅ |
| HU-16 | Notificación nueva orden al vendedor | M. Suárez | ✅ |
| — | Crear entregables RUBRICA (10 documentos) | M. Suárez | ✅ |
| — | Crear .env completo para Eq2 | M. Suárez | ✅ |
| — | Guiones de presentación (8 equipos) | M. Suárez | ✅ |
| — | Git commit + push todos los entregables | M. Suárez | ✅ |

---

## Acuerdos Interequipos Publicados

| Fecha | Equipo | Acuerdo | Estado |
|-------|--------|---------|--------|
| Sprint 1 | Eq1 | Enviar `monto_subtotal` a M6 (no `monto_bruto`) | ✅ Acordado |
| Sprint 1 | Eq2 | Usar JWKS URL `/.well-known/jwks.json` | ✅ Acordado |
| Sprint 2 | Eq2 | URL seguimiento: `/api/seguimiento/{id}/estado` | ✅ Acordado |
| Sprint 2 | Eq4 | Configurar env var verificador de pago en Render | ⏳ Pendiente |
| Sprint 2 | Eq7 | Cargar datos de catálogo en BD producción | ⏳ Pendiente |
| Sprint 3 | Todos | Contrato API versionado v1 congelado | ✅ Acordado |

---

## Impedimentos Registrados y Resolución

| ID | Impedimento | Sprint | Bloquea | Resolución | Estado |
|----|-------------|--------|---------|------------|--------|
| IMP-01 | JWKS URL incorrecta en Eq2 | 1 | Autenticación Eq2 | Fix en render.yaml y .env | ✅ Resuelto |
| IMP-02 | HTTP 500 M5 comprador/vendedor | 2 | Seguimiento frontend | Eliminar `.order()` + try/except | ✅ Resuelto |
| IMP-03 | IndentationError M6 services.py | 2 | Contabilidad | Reescritura 4-espacios | ✅ Resuelto |
| IMP-04 | Eq4 /confirmar retorna 503 | 2 | Confirmación stock | Comunicado a Eq4 (env var) | ⏳ Eq4 |
| IMP-05 | Eq7 catálogo vacío en prod | 2 | Vitrina productos | Comunicado a Eq7 (cargar BD) | ⏳ Eq7 |
| IMP-06 | campo monto_bruto incorrecto Eq1 | 2 | Contabilidad Eq1 | Fix en main.py:644 | ✅ Resuelto |
