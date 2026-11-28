# Despliegue Cloud y DevOps
**Proyecto:** MarcketPlace USC | **Criterio:** 10 puntos  
**Plataformas:** Render (backends) + Vercel (frontend) + GitHub Pages (espejo)

---

## Servicios en Producción — Estado Actual

| Módulo | Plataforma | URL de Producción | Health Endpoint | Estado |
|--------|-----------|-------------------|-----------------|--------|
| M3 Notificaciones | Render | https://marketplace-usc-notificaciones.onrender.com | `/health` | ✅ 200 OK |
| M5 Seguimiento | Render | https://marketplace-usc-seguimiento.onrender.com | `/health` | ✅ 200 OK |
| M6 Contabilidad | Render | https://marketplace-usc-contabilidad.onrender.com | `/health` | ✅ 200 OK |
| Eq1 Órdenes | Render | https://ordenes-thaliana.onrender.com | `/api/health` | ✅ 200 OK |
| Eq2 Pagos | Render | https://marketplace-usc-pagos-staging.onrender.com | `/health` | ✅ 200 OK |
| Eq4 Inventario | Render | https://marketplace-equipo4.onrender.com | `/health` | ✅ 200 OK |
| Eq7 Catálogo | Render | https://marketplace-usc-catalogo.onrender.com | `/health` | ✅ 200 OK |
| Frontend | Vercel | https://marcketplace-usc.vercel.app | — | ✅ LIVE |
| Frontend (espejo) | GitHub Pages | https://fgdiaz-jr.github.io/MarckedPlace-USC/ | — | ✅ LIVE |

---

## Configuración render.yaml — Módulos Propios

```yaml
# render.yaml — M5 Seguimiento
services:
  - type: web
    name: marketplace-usc-seguimiento
    runtime: python
    plan: free
    buildCommand: pip install -r requirements.txt
    startCommand: uvicorn app.main:app --host 0.0.0.0 --port $PORT
    envVars:
      - key: SUPABASE_URL
        value: https://zludypuqnnamouhmjfuu.supabase.co
      - key: SUPABASE_KEY
        sync: false          # configurado en Render Dashboard
      - key: JWKS_URL
        value: https://xmrlazemifmepyahqsrz.supabase.co/auth/v1/.well-known/jwks.json
      - key: JWT_ISSUER
        value: https://xmrlazemifmepyahqsrz.supabase.co/auth/v1
      - key: JWT_AUDIENCE
        value: authenticated
      - key: URL_NOTIFICACIONES
        value: https://marketplace-usc-notificaciones.onrender.com/api
    healthCheckPath: /health
    autoDeploy: true
```

```yaml
# render.yaml — M3 Notificaciones
services:
  - type: web
    name: marketplace-usc-notificaciones
    runtime: python
    plan: free
    buildCommand: pip install -r requirements.txt
    startCommand: uvicorn app.main:app --host 0.0.0.0 --port $PORT
    envVars:
      - key: SUPABASE_URL
        value: https://xmrlazemifmepyahqsrz.supabase.co
      - key: SUPABASE_KEY
        sync: false
      - key: JWKS_URL
        value: https://xmrlazemifmepyahqsrz.supabase.co/auth/v1/.well-known/jwks.json
    healthCheckPath: /health
    autoDeploy: true
```

```yaml
# render.yaml — M6 Contabilidad
services:
  - type: web
    name: marketplace-usc-contabilidad
    runtime: python
    plan: free
    buildCommand: pip install -r requirements.txt
    startCommand: uvicorn app.main:app --host 0.0.0.0 --port $PORT
    envVars:
      - key: SUPABASE_URL
        value: https://xmrlazemifmepyahqsrz.supabase.co
      - key: SUPABASE_KEY
        sync: false
      - key: COMMISSION_RATE
        value: "0.05"
      - key: ESCROW_HOURS
        value: "72"
      - key: FREE_SHIPPING_THRESHOLD
        value: "200000"
      - key: SHIPPING_COST
        value: "15000"
    healthCheckPath: /health
    autoDeploy: true
```

---

## Configuración Vercel — Frontend

```json
{
  "name": "marcketplace-usc",
  "version": 2,
  "builds": [
    { "src": "**/*.html", "use": "@vercel/static" },
    { "src": "**/*.css",  "use": "@vercel/static" },
    { "src": "**/*.js",   "use": "@vercel/static" }
  ],
  "routes": [
    { "src": "/(.*)", "dest": "/$1" }
  ]
}
```

**Branch:** `main` → auto-deploy en cada push  
**URL:** `https://marcketplace-usc.vercel.app`

---

## Pipeline CI/CD — Git Workflow

```
Developer (local)
      │
      │ git commit -m "feat/fix: descripción"
      │
      ▼
GitHub (main branch)
      │
      ├──► Vercel (auto-deploy frontend en <30s)
      │
      └──► Render (auto-deploy backends en 2-3 min)
               │
               ├── pip install -r requirements.txt
               ├── uvicorn app.main:app --host 0.0.0.0 --port $PORT
               └── Health check /health → si falla, rollback automático
```

**Commits relevantes del proyecto:**
| Hash | Mensaje | Fecha |
|------|---------|-------|
| `26ee725` | fix: 3 bugs módulos propios | Sprint 2 |
| `d5867cd` | feat: config.js all services production URLs | Sprint 2 |
| `4bbd269` | fix: comisión 5% sobre subtotal en checkout | Sprint 2 |
| `37a179f` | fix: corregir indentación services.py contabilidad | Sprint 2 |
| `84d4250` | docs: guiones presentación | Sprint 3 |
| `ce7a27b` | docs: guiones detallados 8 módulos | Sprint 3 |
| `998dc8d` | fix: M5 seguimiento error 500 comprador/vendedor | Sprint 3 |

---

## Variables de Entorno — Gestión Segura

| Variable | Dónde se configura | Acceso |
|----------|-------------------|--------|
| `SUPABASE_KEY` | Render Dashboard (secret) | Solo backend |
| `SUPABASE_ANON_KEY` | Vercel / GitHub Pages | Frontend (pública) |
| `JWKS_URL` | render.yaml (valor público) | Backend |
| `DATABASE_URL` | Render Dashboard (secret) | Solo Eq2 (PostgreSQL) |

**Reglas:**
- `.env` está en `.gitignore` — nunca se commitea
- Las claves secretas (`service_role`) solo en Render Dashboard
- El frontend solo usa `anon key` (permisos limitados por RLS)

---

## Docker Compose — Desarrollo Local

```yaml
# docker-compose.yml (para pruebas locales)
version: '3.8'
services:
  seguimiento:
    build: ./modulo-seguimiento
    ports: ["8003:8000"]
    environment:
      - SUPABASE_URL=${SUPABASE_URL}
      - SUPABASE_KEY=${SUPABASE_KEY}
      - JWKS_URL=${JWKS_URL}
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  notificaciones:
    build: ./modulo-notificaciones
    ports: ["8001:8000"]
    environment:
      - SUPABASE_URL=${SUPABASE_URL}
      - SUPABASE_KEY=${SUPABASE_KEY}
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s

  contabilidad:
    build: ./modulo-contabilidad
    ports: ["8002:8000"]
    environment:
      - SUPABASE_URL=${SUPABASE_URL}
      - SUPABASE_KEY=${SUPABASE_KEY}
      - COMMISSION_RATE=0.05
      - ESCROW_HOURS=72
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s

  frontend:
    image: nginx:alpine
    ports: ["3000:80"]
    volumes:
      - ./frontend:/usr/share/nginx/html:ro
```

**Ejecutar localmente:**
```bash
cp .env.example .env   # Completar con credenciales reales
docker compose up --build
# Frontend: http://localhost:3000
# M5:       http://localhost:8003
# M3:       http://localhost:8001
# M6:       http://localhost:8002
```

---

## Evidencia de Disponibilidad

Todos los servicios responden públicamente desde internet:
- Accesibles desde cualquier navegador / Postman / curl
- Sin restricciones de IP
- HTTPS habilitado (Render + Vercel proveen TLS automático)
- Health checks configurados en Render para auto-reinicio
