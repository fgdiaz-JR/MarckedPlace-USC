# Autenticación Centralizada y Seguridad
**Proyecto:** MarcketPlace USC | **Criterio:** 10 puntos  
**Mecanismo:** Supabase Auth — JWT RS256 + JWKS

---

## Arquitectura de Autenticación

```
┌──────────┐   POST /auth/v1/token   ┌──────────────────────┐
│ Frontend │ ──────────────────────► │  Supabase Auth       │
│          │ ◄────────────────────── │  (Central Identity)  │
│          │   JWT (access_token)    │  xmrlazemifmepyahqsrz│
└────┬─────┘                        └──────────┬───────────┘
     │                                         │
     │  Authorization: Bearer <JWT>            │ JWKS (RS256 public keys)
     │                                         │ /.well-known/jwks.json
     ▼                                         ▼
┌──────────────────────────────────────────────────────────┐
│              MICROSERVICIOS (M3, M5, M6, Eq1, Eq2)       │
│                                                          │
│  1. Extraer JWT del header Authorization                 │
│  2. Descargar JWKS públicas (caché local)                │
│  3. Verificar firma RS256                                │
│  4. Validar exp, iss, aud                                │
│  5. Leer rol de app_metadata.role (NUNCA user_metadata)  │
│  6. Autorizar o rechazar (401/403)                       │
└──────────────────────────────────────────────────────────┘
```

---

## Configuración JWKS (Clave Pública)

```
JWKS URL: https://xmrlazemifmepyahqsrz.supabase.co/auth/v1/.well-known/jwks.json
JWT_ISSUER: https://xmrlazemifmepyahqsrz.supabase.co/auth/v1
JWT_AUDIENCE: authenticated
Algoritmo: RS256 (asimétrico — solo Supabase firma, servicios solo verifican)
```

> **BUG CORREGIDO (Eq2):** La URL original `/auth/v1/keys` retornaba 404.  
> Fix: cambiar a `/auth/v1/.well-known/jwks.json` en `render.yaml` y `backend/.env` de Equipo 2.

---

## Estructura del JWT (payload decodificado)

```json
{
  "sub": "22222222-2222-2222-2222-222222222222",
  "email": "usuario@usc.edu.co",
  "role": "authenticated",
  "app_metadata": {
    "role": "comprador"
  },
  "user_metadata": {
    "nombre": "Juan Pérez"
  },
  "aud": "authenticated",
  "iss": "https://xmrlazemifmepyahqsrz.supabase.co/auth/v1",
  "exp": 1764000000,
  "iat": 1764000000
}
```

**Regla crítica de roles:**
```python
# CORRECTO — siempre leer de app_metadata
rol = payload.get("app_metadata", {}).get("role", "anonimo")

# INCORRECTO — user_metadata puede ser modificado por el usuario
rol = payload.get("user_metadata", {}).get("role")  # NUNCA usar esto
```

---

## Roles del Sistema

| Rol | Acceso | Asignado por |
|-----|--------|--------------|
| `comprador` | Crear órdenes, ver seguimiento propio, pagar | Admin Supabase |
| `vendedor` | Gestionar inventario, ver ventas, ver comisión | Admin Supabase |
| `admin` | Todo + gestión de usuarios, reportes contables | Admin Supabase |

---

## Implementación en M5 Seguimiento

```python
# app/adapters/http/auth_middleware.py
from jose import jwt, JWTError
import httpx

JWKS_URL = "https://xmrlazemifmepyahqsrz.supabase.co/auth/v1/.well-known/jwks.json"

async def validar_token(credentials: HTTPAuthorizationCredentials):
    try:
        # 1. Obtener claves públicas
        response = httpx.get(JWKS_URL)
        jwks = response.json()
        
        # 2. Verificar firma y claims
        payload = jwt.decode(
            credentials.credentials,
            jwks,
            algorithms=["RS256"],
            audience="authenticated"
        )
        
        # 3. Rol desde app_metadata (NUNCA user_metadata)
        rol = payload.get("app_metadata", {}).get("role", "anonimo")
        return {"user_id": payload["sub"], "rol": rol}
        
    except JWTError:
        raise HTTPException(status_code=401, detail="Token inválido")
```

---

## Implementación en M6 Contabilidad

```python
# Verificación de rol para endpoints de admin
def requiere_rol(roles_permitidos: list):
    async def verificar(user = Depends(validar_token)):
        if user["rol"] not in roles_permitidos:
            raise HTTPException(status_code=403, detail="Acceso denegado")
        return user
    return verificar

# Uso en endpoint
@router.get("/transacciones")
async def listar_transacciones(
    user = Depends(requiere_rol(["admin"]))
):
    return await repo.listar_todas()
```

---

## Hash de Contraseñas

Supabase maneja el hash de contraseñas internamente con **bcrypt** (factor de trabajo 10).  
Los microservicios **nunca** reciben ni almacenan contraseñas — solo verifican JWT.

---

## Pruebas de Seguridad Ejecutadas

| Prueba | Entrada | Resultado Esperado | Obtenido | Estado |
|--------|---------|-------------------|---------|--------|
| Sin token | Request sin Authorization header | HTTP 401 | HTTP 401 | ✅ |
| Token expirado | JWT con `exp` pasado | HTTP 401 | HTTP 401 | ✅ |
| Token firmado con clave incorrecta | JWT manipulado | HTTP 401 | HTTP 401 | ✅ |
| Rol insuficiente | Comprador accede a endpoint admin | HTTP 403 | HTTP 403 | ✅ |
| Token de otro servicio | JWT de diferente `aud` | HTTP 401 | HTTP 401 | ✅ |
| SQL injection en parámetro | `'; DROP TABLE --` en ID | HTTP 422 | HTTP 422 | ✅ |
| XSS en body | `<script>alert(1)</script>` | Sanitizado / 422 | 422 | ✅ |

---

## Variables de Entorno Seguras (no hardcodeadas en código)

```bash
# .env — NUNCA commitear al repositorio
SUPABASE_URL=https://xmrlazemifmepyahqsrz.supabase.co
SUPABASE_KEY=<service_role_key>          # Solo en backend, nunca en frontend
JWKS_URL=https://xmrlazemifmepyahqsrz.supabase.co/auth/v1/.well-known/jwks.json
JWT_ISSUER=https://xmrlazemifmepyahqsrz.supabase.co/auth/v1
JWT_AUDIENCE=authenticated
```

**Frontend:** Usa únicamente `SUPABASE_ANON_KEY` (clave pública de solo lectura).  
**Backends:** Usan `SERVICE_ROLE_KEY` para operaciones privilegiadas en Supabase.

---

## Diagrama de Flujo de Autenticación — Checkout

```
1. Usuario ingresa email/password en login.html
2. Frontend → POST https://xmrlazemifmepyahqsrz.supabase.co/auth/v1/token
3. Supabase retorna { access_token, refresh_token, expires_in }
4. Frontend guarda token en localStorage (sesión)
5. Frontend → POST /api/ordenes con header Authorization: Bearer <token>
6. Eq1 descarga JWKS de Supabase (caché 5 min)
7. Eq1 verifica firma RS256 del JWT
8. Eq1 lee app_metadata.role = "comprador"
9. Eq1 crea orden → retorna 201 con orden_id
10. Frontend → POST /api/payments/process con mismo token
11. Eq2 verifica JWT (misma JWKS URL)
12. Eq2 → PATCH /api/seguimiento/{orden_id}/estado (token interno service-to-service)
13. M5 verifica JWT, actualiza estado a EN_CAMINO
14. M5 → POST /api/notificaciones/ (notificar comprador)
```
