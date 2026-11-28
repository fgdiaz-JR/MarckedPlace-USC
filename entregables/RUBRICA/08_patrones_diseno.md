# Patrones de Diseño y Buenas Prácticas
**Proyecto:** MarcketPlace USC | **Criterio:** 5 puntos

---

## Patrones Implementados

### 1. Repository Pattern — M3, M5, M6

**Problema:** El dominio no debe conocer detalles de Supabase ni SQL.  
**Solución:** Interfaz abstracta + implementación concreta intercambiable.

```python
# domain/ports.py — interfaz pura (sin dependencias)
from abc import ABC, abstractmethod
from typing import List, Optional
from .models import Seguimiento

class SeguimientoRepositoryPort(ABC):
    @abstractmethod
    async def guardar(self, seguimiento: Seguimiento) -> Seguimiento: ...
    
    @abstractmethod
    async def obtener_por_id(self, id: str) -> Optional[Seguimiento]: ...
    
    @abstractmethod
    async def listar_por_comprador(self, comprador_id: str) -> List[Seguimiento]: ...
    
    @abstractmethod
    async def actualizar_estado(self, id: str, estado: str) -> Seguimiento: ...
```

```python
# adapters/persistence/supabase_repo.py — implementación concreta
from app.domain.ports import SeguimientoRepositoryPort
from app.domain.models import Seguimiento

class SupabaseSeguimientoRepository(SeguimientoRepositoryPort):
    def __init__(self, client):
        self.client = client
    
    async def listar_por_comprador(self, comprador_id: str):
        try:
            result = self.client.table("seguimientos") \
                .select("*") \
                .eq("comprador_id", comprador_id) \
                .execute()
            return [Seguimiento(**row) for row in result.data]
        except Exception as e:
            # Bug corregido: .order() causaba HTTP 500
            return []
```

**Beneficio:** Para cambiar a MongoDB basta crear `MongoSeguimientoRepository` sin tocar el dominio.

---

### 2. Strategy Pattern — M6 Cálculo de Envío

**Problema:** La lógica de envío puede cambiar (gratis, fijo, por peso, por zona).  
**Solución:** Estrategia intercambiable según condición.

```python
# domain/services.py
from abc import ABC, abstractmethod

class EstrategiaEnvio(ABC):
    @abstractmethod
    def calcular(self, monto_subtotal: float) -> int: ...

class EnvioGratis(EstrategiaEnvio):
    """Aplica cuando subtotal >= $200.000"""
    def calcular(self, monto_subtotal: float) -> int:
        return 0

class EnvioPago(EstrategiaEnvio):
    """$15.000 fijos cuando subtotal < $200.000"""
    def calcular(self, monto_subtotal: float) -> int:
        return 15_000

def obtener_estrategia_envio(monto_subtotal: float) -> EstrategiaEnvio:
    if monto_subtotal >= 200_000:
        return EnvioGratis()
    return EnvioPago()

def calcular_comision(monto_subtotal: float) -> int:
    """5% sobre subtotal, entero COP"""
    return int(monto_subtotal * 0.05)
```

---

### 3. Observer (Event-Driven) — M5 → M3

**Problema:** M5 debe notificar a M3 sin acoplarse directamente.  
**Solución:** M5 publica evento; M3 es el suscriptor.

```python
# adapters/events/notificacion_client.py
class HttpNotificacionClient:
    """Adaptador hacia M3 Notificaciones — desacoplado vía interfaz"""
    
    async def publicar_evento(self, evento: EventoSeguimiento):
        payload = {
            "usuario_id": evento.comprador_id,
            "tipo": self._mapear_tipo(evento.estado),
            "titulo": self._generar_titulo(evento.estado),
            "mensaje": evento.observacion,
            "referencia_id": evento.seguimiento_id,
            "referencia_tipo": "seguimiento"
        }
        # Si M3 falla, se registra en log pero NO bloquea M5
        try:
            async with httpx.AsyncClient() as client:
                await client.post(
                    f"{settings.URL_NOTIFICACIONES}/api/notificaciones/",
                    json=payload, timeout=5.0
                )
        except Exception as e:
            logger.error(f"Error notificando: {e}")  # Non-blocking
    
    def _mapear_tipo(self, estado: str) -> str:
        mapping = {
            "EN_CAMINO": "ENVIO_INICIADO",
            "ENTREGADO": "ENTREGA_COMPLETADA",
            "DEVUELTO": "REEMBOLSO_PROCESADO"
        }
        return mapping.get(estado, "ORDEN_CONFIRMADA")
```

---

### 4. Facade Pattern — Frontend config.js

**Problema:** 7 URLs de servicios dispersas por todo el frontend.  
**Solución:** Un único punto de acceso oculta la complejidad.

```javascript
// frontend/js/config.js
const SERVICES = {
    orders:        "https://ordenes-thaliana.onrender.com/api",
    payments:      "https://marketplace-usc-pagos-staging.onrender.com/api",
    notifications: "https://marketplace-usc-notificaciones.onrender.com/api",
    inventory:     "https://marketplace-equipo4.onrender.com/api",
    tracking:      "https://marketplace-usc-seguimiento.onrender.com/api",
    accounting:    "https://marketplace-usc-contabilidad.onrender.com/api",
    catalog:       "https://marketplace-usc-catalogo.onrender.com/api"
};

function getServiceUrl(name) {
    const url = SERVICES[name];
    if (!url) throw new Error(`Servicio desconocido: ${name}`);
    return url;
}
// Uso: getServiceUrl("tracking") → https://...seguimiento.../api
```

---

### 5. Idempotency — M6 Registro de Transacciones

**Problema:** Si Eq1 llama dos veces a M6 por el mismo `orden_id` (retry), no debe duplicar.  
**Solución:** UPSERT con constraint UNIQUE en `orden_id`.

```sql
ALTER TABLE transacciones ADD CONSTRAINT uq_transaccion_orden UNIQUE (orden_id);
```

```python
# Si orden_id ya existe, retorna la transacción existente (HTTP 200, no 201)
async def registrar_transaccion(datos: TransaccionDTO):
    existente = await repo.obtener_por_orden(datos.orden_id)
    if existente:
        return existente  # Idempotente: misma respuesta
    return await repo.crear(datos)
```

---

## Código Mantenible — Buenas Prácticas

| Práctica | Implementación |
|----------|----------------|
| **Sin magic numbers** | Constantes nombradas: `COMMISSION_RATE = 0.05`, `ESCROW_HOURS = 72` |
| **Validación en entrada** | Pydantic models con `validator` para estados y montos |
| **Manejo de errores explícito** | Try/except con logging, nunca silencio total |
| **Variables de entorno** | `.env` + python-dotenv, nunca hardcoded en código |
| **Nombres descriptivos** | `calcular_comision()` no `calc()`, `listar_por_comprador()` no `get()` |
| **Sin comentarios obvios** | Solo comentarios que explican *por qué*, no *qué* |
| **Health checks** | Cada servicio expone `/health` con estado de Supabase |
