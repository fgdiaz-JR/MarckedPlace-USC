# Guión de Presentación — Módulo 6: Contabilidad y Escrow
## Marketplace USC · Desarrollado por Equipo 6

---

## 1. ¿Qué hace este módulo y por qué existe?

En el comercio electrónico, el dinero no debería ir directamente del comprador al vendedor. ¿Por qué? Porque el comprador no sabe si el vendedor realmente enviará el producto. Y el vendedor no sabe si el comprador está actuando de buena fe. Se necesita un intermediario de confianza que retenga el dinero hasta que ambas partes cumplan.

Ese mecanismo se llama **Escrow** (depósito en garantía). El Módulo 6 implementa el Escrow del Marketplace USC: retiene el dinero cuando se paga, lo libera al vendedor después de que el comprador confirma la entrega (o automáticamente en 72 horas), y lo congela si hay una disputa.

Adicionalmente, este módulo calcula y registra la **comisión del 5%** que la Universidad cobra por intermediar la transacción, llevando un libro contable de todos los movimientos.

**¿Por qué un módulo separado y no incluirlo en Pagos?**
Porque Contabilidad tiene requerimientos de auditoría propios. Cada centavo que pasa por el Marketplace debe tener un asiento contable trazable. La lógica de auditoría y retención es independiente de cómo se procesa el pago (PSE, QR o COD).

---

## 2. La regla del 5% — Cómo se calcula y por qué así

La comisión del 5% se aplica **únicamente sobre el subtotal de productos**, no sobre el total con envío ni con IVA.

**¿Por qué no sobre el total?**
- El costo de envío va íntegramente a la transportadora. La plataforma no presta el servicio de transporte, solo lo facilita.
- El IVA es un impuesto que va al Estado. Cobrar comisión sobre el IVA sería cobrar sobre dinero que no es ni del comprador ni del vendedor.

```
Ejemplo de un pedido:
  Subtotal productos:  $200.000
  IVA (19%):           $ 38.000
  Envío:               $ 15.000
  Total pagado:        $253.000

  Comisión 5%:  $200.000 × 0.05 = $10.000  ← solo sobre subtotal
  Neto vendedor: $253.000 - $10.000 = $243.000
```

**¿Por qué redondear al entero más cercano?**
Los centavos en transacciones de pesos colombianos generan inconsistencias en transferencias bancarias. El Banco de la República colombiano opera en enteros de COP.

---

## 3. El ciclo de vida del Escrow — Detallado

```
ESTADO: RETENIDO
  ← Se crea cuando Equipo 2 confirma que el pago fue procesado
  ← Los campos que llegan: pedido_id, vendedor_id, comprador_id,
     monto_subtotal (base del 5%), monto_envio, monto_bruto (total)
  → El módulo calcula: comision = round(monto_subtotal × 5%, 0)
  → El módulo calcula: neto_vendedor = monto_bruto - comision
  → Registra asiento en cont_movimientos tipo VENTA_INGRESO_ESCROW
  → Los fondos quedan "congelados" — ni el vendedor los puede tocar

        ↓ (M5 Seguimiento llama a marcar-entrega)

ESTADO: RETENIDO (con fecha_entrega y fecha_limite_liberacion activas)
  ← M5 informa que el producto fue entregado físicamente
  → El módulo registra fecha_entrega = ahora
  → Calcula fecha_limite_liberacion = ahora + 72 horas
  → Comienza el conteo regresivo

        ↓ (pasan 72 horas o comprador indica conformidad)

ESTADO: LIBERADO
  → El módulo registra dos asientos contables:
     1. LIBERACION_ESCROW_A_SALDO: neto_vendedor pasa a saldo disponible
     2. COMISION_PLATAFORMA_5PCT: comision queda en cuenta de la plataforma
  → El vendedor puede retirar su dinero

        ↓ (si hay PQR antes de las 72 horas)

ESTADO: BLOQUEADO_PQR
  ← M5 llama a bloquear cuando un comprador reporta un problema grave
  → Los fondos quedan congelados indefinidamente
  → Solo el ADMIN puede resolver y decidir si liberar o reembolsar

        ↓ (si ADMIN decide reembolso)

ESTADO: REEMBOLSADO
  → El dinero regresa al comprador
  → Asiento contable de reversión
```

---

## 4. El libro contable (cont_movimientos)

Cada evento financiero genera un asiento en `cont_movimientos`. Esto permite a la universidad tener un registro auditado de todas las transacciones:

| Tipo de movimiento | Naturaleza | Cuándo |
|-------------------|-----------|--------|
| `VENTA_INGRESO_ESCROW` | CRÉDITO | Al crear la retención |
| `LIBERACION_ESCROW_A_SALDO` | DÉBITO | Al liberar fondos al vendedor |
| `COMISION_PLATAFORMA_5PCT` | CRÉDITO | Al liberar (comisión reconocida) |
| `BLOQUEO_PQR` | DÉBITO | Al congelar por disputa |

**¿Por qué doble entrada (crédito/débito)?**
Es el principio contable universal de partida doble. Garantiza que los totales del sistema siempre estén balanceados y facilita la auditoría financiera.

---

## 5. Panel del administrador — Protegido por rol

```
GET /api/contabilidad/resumen-general
← Requiere JWT con app_metadata.role = "ADMIN"
      ↓
{
  "total_ventas_brutas": 5000000,
  "total_comisiones_5pct": 250000,  ← ingreso de la universidad
  "total_en_custodia_retenido": 3000000,
  "total_liberado_vendedores": 1900000,
  "total_bloqueado_pqr": 100000,
  "cantidad_ordenes_escrow": 23
}
```

**¿Por qué el ADMIN necesita JWT válido y no solo una password?**
Porque el JWT contiene información del usuario (quién está accediendo) y está firmado por Supabase (no puede ser falsificado). Un sistema basado solo en password no deja rastro de auditoría.

---

## 6. Idempotencia — Protección contra doble cobro

Si el Equipo 2 (Pagos) tiene un error de red y reintenta crear el Escrow, el módulo verifica antes de insertar:

```python
existing = db.table("cont_escrow").select("*").eq("pedido_id", pedido_id).execute()
if existing.data:
    return existing.data[0]  # Devuelve el existente, no crea uno nuevo
```

Esto previene que un mismo pedido tenga dos retenciones Escrow por un reintento.

---

## 7. Interconexiones

```
← EQUIPO 2 llama a M6:
   POST /api/contabilidad/escrow/retener     → al confirmar el pago
   POST /api/contabilidad/escrow/liberar     → al aprobar (pago digital)
   POST /api/contabilidad/escrow/bloquear    → al cancelar

← MÓDULO 5 llama a M6 automáticamente:
   POST /api/contabilidad/escrow/marcar-entrega/{id}  → al entregar
   POST /api/contabilidad/escrow/bloquear/{id}        → al reportar PQR

← FRONTEND llama a M6:
   GET /api/contabilidad/resumen-general     → admin-accounting.html (solo ADMIN)
   GET /api/contabilidad/vendedor/{id}       → balance del vendedor
```

---

## 8. URL de producción

- **API:** https://marketplace-usc-contabilidad.onrender.com
- **Docs:** https://marketplace-usc-contabilidad.onrender.com/docs
- **Health:** https://marketplace-usc-contabilidad.onrender.com/health → `{"status":"healthy"}`
