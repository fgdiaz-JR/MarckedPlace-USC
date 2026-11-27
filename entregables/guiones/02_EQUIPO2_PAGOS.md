# Guión de Presentación — Equipo 2: Pasarela de Pagos
## Marketplace USC · marketplace-usc-pagos-staging.onrender.com

---

## 1. ¿Qué hace este módulo y por qué existe?

El pago es el momento más crítico de cualquier comercio electrónico. Un error aquí puede significar que el dinero se descuente pero la orden no se registre, o que el stock quede bloqueado sin que nadie haya pagado. Por eso existe un módulo dedicado exclusivamente a orquestar este proceso.

El Equipo 2 no solo procesa el pago con la pasarela bancaria — es el **coordinador de la transacción completa**. Su responsabilidad es garantizar que, al finalizar el proceso de pago, el sistema esté en un estado coherente: la orden está actualizada, el inventario confirmado, el dinero retenido en Escrow y el comprador notificado.

**¿Por qué un módulo separado y no incluirlo en Órdenes?**
Porque el procesamiento de pagos tiene requerimientos de seguridad propios: manejo de llaves bancarias, idempotencia de reintentos, lógica de rollback. Mezclarlo con la lógica de órdenes aumentaría la complejidad y el riesgo.

---

## 2. Métodos de pago implementados

### PSE (Pagos Seguros en Línea)
Estándar colombiano para transferencias bancarias en línea. El comprador elige su banco, la pasarela redirige, y al retornar se confirma el pago. Es instantáneo y definitivo.

### QR (Código de respuesta rápida)
El sistema genera un código QR con el monto y referencia. El comprador lo escanea desde su app bancaria. Es asíncrono: el backend espera el webhook de confirmación de la pasarela.

### COD (Cash On Delivery — Contra Entrega)
El flujo más complejo porque involucra dos momentos de pago:
- **Ahora:** anticipo de $50.000 para comprometer al comprador
- **Al recibir:** el saldo restante pagado al transportador

Esto requiere un Escrow parcial y una secuencia de estados diferente.

---

## 3. Cómo funciona por dentro — Flujo detallado

### Flujo PSE / QR (pago digital)

```
PASO 1 — Frontend envía solicitud de pago
  POST /api/pagos/procesar
  { orden_id, metodo: "PSE", monto_subtotal, monto_envio, monto_bruto }

PASO 2 — Equipo 2 verifica la orden
  GET https://ordenes-thaliana.onrender.com/api/ordenes/{orden_id}
  → Confirma que existe, pertenece al comprador y está en PENDIENTE_PAGO

PASO 3 — Crea retención Escrow (antes de cobrar)
  POST https://marketplace-usc-contabilidad.onrender.com/api/contabilidad/escrow/retener
  { pedido_id, monto_subtotal, monto_envio, monto_bruto, vendedor_id, comprador_id }
  → El dinero queda "prometido" en custodia antes de procesarlo

PASO 4 — Procesa con la pasarela bancaria
  → Llama a la API de la pasarela (PSE/QR/otro)

PASO 5A — Pago APROBADO:
  a) POST /api/inventario/confirmar/{ref}  → descuenta stock definitivamente
  b) POST /api/contabilidad/escrow/liberar → activa retención (inicia conteo 72h)
  c) PUT  /api/ordenes/{id}/estado { nuevo_estado: "CONFIRMADA" }
  d) PUT  /api/seguimiento/{id}/estado { estado: "PENDIENTE_DESPACHO" }
  e) POST /api/notificaciones × 2 → al comprador y al vendedor

PASO 5B — Pago RECHAZADO:
  a) POST /api/inventario/liberar/{ref}    → devuelve stock reservado
  b) POST /api/contabilidad/escrow/bloquear → cancela la retención
  c) PUT  /api/ordenes/{id}/estado { nuevo_estado: "CANCELADA" }
  d) POST /api/notificaciones → notifica el rechazo al comprador
```

**Por qué crear el Escrow ANTES de cobrar:** Si se cobra primero y falla la creación del Escrow, el dinero quedaría en tránsito sin registro contable. Al crear el Escrow primero (en estado RETENIDO), se garantiza que siempre existe un registro antes de cualquier movimiento de dinero.

### Flujo COD (Contra Entrega)

```
PASO 1 — Cobrar anticipo ($50.000)
  → Procesa el anticipo con la pasarela
  → Si aprobado:

PASO 2 — Confirmar inventario
  POST /api/inventario/confirmar/{ref}
  → El producto queda reservado para este comprador específico

PASO 3 — Actualizar estado
  PUT /api/ordenes/{id}/estado { nuevo_estado: "EN_PREPARACION" }
  ← NO es PAGADO porque el pago total aún no se recibió

PASO 4 — Crear Escrow parcial
  → Solo por el anticipo, el saldo se cerrará al entregar

PASO 5 — Al entregar (lo hace Módulo 5):
  → Seguimiento llama a Contabilidad para cerrar el Escrow completo
```

---

## 4. Idempotencia — Por qué es fundamental

Si la red falla después de que el banco cobra pero antes de que el backend responda, el frontend podría reintentar la solicitud. Sin idempotencia, esto causaría:
- Dos cargos bancarios al comprador
- Dos entradas en Escrow
- Stock confirmado dos veces

La solución es usar una **clave de idempotencia** (`idempotency_key`) en cada solicitud. Antes de procesar, el módulo verifica si ya existe una transacción con esa clave. Si sí existe, devuelve el resultado anterior sin volver a cobrar.

---

## 5. Interconexiones con otros módulos

```
← FRONTEND llama a Equipo 2:
   POST /api/pagos/procesar   → único punto de entrada del proceso de pago

→ Equipo 2 llama a EQUIPO 1:
   GET /api/ordenes/{id}         verificar orden
   PUT /api/ordenes/{id}/estado  actualizar estado

→ Equipo 2 llama a EQUIPO 4:
   POST /api/inventario/confirmar/{ref}  confirmar stock
   POST /api/inventario/liberar/{ref}    revertir si falla

→ Equipo 2 llama a MÓDULO 6:
   POST /api/contabilidad/escrow/retener   crear retención
   POST /api/contabilidad/escrow/liberar   activar retención
   POST /api/contabilidad/escrow/bloquear  cancelar retención

→ Equipo 2 llama a MÓDULO 5:
   PUT /api/seguimiento/{id}/estado   actualizar estado del envío

→ Equipo 2 llama a MÓDULO 3:
   POST /api/notificaciones × 2   comprador y vendedor
```

---

## 6. Variables de entorno necesarias

```env
SUPABASE_URL       = https://xmrlazemifmepyahqsrz.supabase.co
SUPABASE_KEY       = (service_role key)
URL_ORDENES        = https://ordenes-thaliana.onrender.com
URL_INVENTARIO     = https://marketplace-equipo4.onrender.com
URL_CONTABILIDAD   = https://marketplace-usc-contabilidad.onrender.com
URL_SEGUIMIENTO    = https://marketplace-usc-seguimiento.onrender.com
URL_NOTIFICACIONES = https://marketplace-usc-notificaciones.onrender.com
CORS_ALLOWED_ORIGINS = https://marcketplace-usc.vercel.app,https://fgdiaz-jr.github.io
```

---

## 7. URL de producción

**Base:** https://marketplace-usc-pagos-staging.onrender.com
**Docs:** https://marketplace-usc-pagos-staging.onrender.com/docs
