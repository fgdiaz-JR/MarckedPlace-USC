# Guión de Presentación — Módulo 5: Seguimiento de Entregas
## Marketplace USC · Desarrollado por Equipo 6

---

## 1. ¿Qué hace este módulo y por qué existe?

Después de que se confirma el pago, el comprador tiene una pregunta urgente: **¿dónde está mi pedido?** El Módulo 5 responde esa pregunta en todo momento. Registra cada evento físico del envío (recogida, en tránsito, en destino, entregado) y coordina con Contabilidad para que los fondos no se liberen al vendedor hasta que la entrega esté confirmada.

Este módulo también actúa como árbitro en disputas: si hay una PQR (queja, reclamo), congela el Escrow automáticamente para proteger al comprador mientras se resuelve.

**¿Por qué un módulo separado de Órdenes?**
La logística tiene actores diferentes: mientras la orden la gestiona el vendedor, el seguimiento lo operan las transportadoras y el personal de despacho. Separar estas responsabilidades permite que, en el futuro, una transportadora externa pueda actualizar el estado vía API sin tener acceso a la información comercial de la orden.

---

## 2. Tecnología y base de datos propia

El Módulo 5 tiene su **propio proyecto Supabase** (`zludypuqnnamouhmjfuu.supabase.co`), separado del Supabase central. Esto es una decisión deliberada de aislamiento:
- Si la base de datos central tiene un problema, el seguimiento puede seguir funcionando
- Los datos logísticos (guías, transportadoras, evidencias) son operativos, no transaccionales

---

## 3. Cómo funciona por dentro — Flujo detallado

### 3.1 Creación del seguimiento

Cuando el Equipo 2 confirma el pago, llama inmediatamente a:

```
POST /api/seguimiento/crear
{
  "pedido_id": "uuid-de-la-orden",
  "vendedor_id": "uuid",
  "comprador_id": "uuid",
  "origen": "Bogotá",
  "destino": "Cali",
  "direccion_entrega": "Cra 5 #10-20, Barrio El Peñón",
  "transportadora": "COORDINADORA",
  "peso_kg": 1.5,
  "valor_declarado": 215000
}
      ↓
El módulo:
  1. Genera un número de guía único: USC-{8 caracteres aleatorios en mayúscula}
  2. Calcula fecha estimada de entrega (hoy + 5 días hábiles)
  3. Crea el registro con estado inicial PENDIENTE
  4. Devuelve la guía para que el Frontend la muestre al comprador
```

**Por qué generar la guía internamente y no depender de la transportadora:**
En producción, la guía vendría del API de Coordinadora o Servientrega. En el contexto académico, generamos una guía de formato `USC-XXXXXXXX` que sigue el mismo patrón y permite probar el flujo completo sin depender de APIs externas de pago.

### 3.2 Actualización de estados

```
PUT /api/seguimiento/{numero_guia}/estado
{ "estado": "EN_TRANSITO", "ubicacion_actual": "Bogotá - Centro de distribución" }
      ↓
El módulo:
  1. Valida que el estado sea uno de los permitidos en ESTADOS_VALIDOS
  2. Actualiza el registro en Supabase
  3. Si estado == EN_TRANSITO:
     → Llama a M3: "Tu pedido ya va en camino a Cali"
  4. Si estado == EN_DESTINO:
     → Llama a M3: "Tu pedido llegó a tu ciudad"
```

**Por qué validar estados contra una lista fija (ESTADOS_VALIDOS):**
Sin esta validación, un actor malicioso o un bug podría poner una orden en estado `"ENTREGADO"` sin que realmente se haya entregado, liberando el Escrow prematuramente. La lista fija es la barrera de protección.

### 3.3 Registro de entrega — El evento más importante

```
POST /api/seguimiento/{numero_guia}/entregar
{
  "foto_evidencia_url": "https://cdn.xxx.com/foto_entrega.jpg",
  "receptor_nombre": "María García",
  "receptor_documento": "1234567890"
}
      ↓
El módulo:
  1. Marca el estado como ENTREGADO
  2. Guarda la foto de evidencia en tabla ent_evidencias
  3. Registra nombre y documento del receptor
  4. Notifica al comprador: "¡Tu pedido fue entregado! Tienes 72h para reportar inconvenientes"
  5. ← ACCIÓN CRÍTICA: llama a M6 Contabilidad:
     POST /api/contabilidad/escrow/marcar-entrega/{pedido_id}
     → Inicia el conteo de 72 horas para liberar los fondos al vendedor
```

**Por qué la evidencia fotográfica:**
En disputas, la foto de entrega es la prueba legal de que el paquete llegó. Sin ella, el vendedor no tiene cómo demostrar que cumplió. Es el equivalente digital de la firma en el acuse de recibo.

**Por qué 72 horas:**
Es el tiempo que se le da al comprador para revisar el pedido y reportar problemas (producto diferente, dañado, incompleto). Después de 72 horas, se asume conformidad y el dinero se libera automáticamente al vendedor.

### 3.4 PQR — Queja o reclamo

```
POST /api/seguimiento/{numero_guia}/pqr
{
  "tipo_pqr": "DANO",
  "descripcion": "El producto llegó con la pantalla rota",
  "evidencia_url": "https://cdn.xxx.com/dano.jpg"
}
      ↓
El módulo:
  1. Guarda la evidencia del daño
  2. Si tipo_pqr es PERDIDA, DANO o ENTREGA_INCORRECTA:
     → Marca el seguimiento como FALLIDO
  3. Notifica al comprador Y al vendedor
  4. ← Llama a M6: congela el Escrow
     POST /api/contabilidad/escrow/bloquear/{pedido_id}
     → Los fondos quedan congelados hasta resolución manual por Admin
```

---

## 4. Estados del ciclo de vida

```
PENDIENTE
   ↓ (Equipo 2 confirma pago COD)
PENDIENTE_DESPACHO  ← exclusivo para contra entrega
   ↓ (vendedor entrega a transportadora)
RECOGIDO
   ↓ (en camino)
EN_TRANSITO  ← notifica automáticamente al comprador
   ↓ (llegó a la ciudad destino)
EN_DESTINO   ← notifica automáticamente al comprador
   ↓ (transportador entrega en puerta)
ENTREGADO    ← inicia 72h para liberar Escrow
   ↓ (si hay problemas)
DEVOLUCION / FALLIDO  ← congela Escrow
```

---

## 5. Interconexiones

```
← EQUIPO 2 llama a M5 al confirmar pago:
   POST /api/seguimiento/crear

← EQUIPO 2 llama a M5 en COD:
   PUT /api/seguimiento/{guia}/estado { estado: "PENDIENTE_DESPACHO" }

→ M5 llama a MÓDULO 3 automáticamente:
   POST /api/notificaciones  (EN_TRANSITO, EN_DESTINO, ENTREGADO, PQR)

→ M5 llama a MÓDULO 6 automáticamente:
   POST /api/contabilidad/escrow/marcar-entrega/{id}  (al entregar)
   POST /api/contabilidad/escrow/bloquear/{id}        (al reportar PQR)

← FRONTEND llama a M5:
   GET /api/seguimiento/pedido/{id}  → tracking.html
```

---

## 6. URL de producción

- **API:** https://marketplace-usc-seguimiento.onrender.com
- **Docs:** https://marketplace-usc-seguimiento.onrender.com/docs
- **Health:** https://marketplace-usc-seguimiento.onrender.com/health → `{"status":"healthy","supabase_connected":true}`
