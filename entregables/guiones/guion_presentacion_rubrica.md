# Guión de Presentación — Entregable por Entregable
**Proyecto:** MarcketPlace USC | **Construcción de Software II — 2026B**  
**Total:** 145 puntos | **Tiempo estimado:** 25–30 minutos

> **Instrucciones de uso:** Leer en voz alta la parte en cursiva. Los pasos en negrilla son acciones que debes hacer en pantalla.

---

## APERTURA (1 minuto)

> *"Buenos días / Buenas tardes. Somos el equipo responsable del **Frontend Principal**, del **Módulo 5 Seguimiento**, del **Módulo 3 Notificaciones** y del **Módulo 6 Contabilidad**. Vamos a demostrar el sistema funcionando en producción, y luego presentamos cada entregable según la rúbrica."*

**Acción:** Abrir en el navegador:  
👉 `https://marcketplace-usc.vercel.app/login.html`

---

## 1. ARQUITECTURA HEXAGONAL — 10 puntos
**Archivo:** `entregables/RUBRICA/04_arquitectura_hexagonal.md`

### Lo que dices:
> *"Nuestra arquitectura sigue el patrón de Puertos y Adaptadores. El dominio de negocio no conoce ni FastAPI, ni Supabase, ni ningún framework. Los adaptadores de entrada son los routers HTTP de FastAPI. Los adaptadores de salida son los repositorios que hablan con Supabase."*

> *"Por ejemplo, en M5 Seguimiento, `services.py` contiene solo reglas de negocio puras: validar estados de envío, calcular transiciones. No tiene ningún `import supabase`. Eso lo maneja el adaptador `supabase_repo.py`. Si mañana cambiamos a MongoDB, solo cambiamos ese archivo."*

### Lo que muestras en pantalla:
1. **Abrir GitHub:** `https://github.com/fgdiaz-JR/MarckedPlace-USC`
2. Navegar a `modulo-seguimiento/app/domain/services.py` — mostrar que solo importa objetos de dominio
3. Navegar a `modulo-seguimiento/app/adapters/` — mostrar carpeta `http/` y `persistence/`
4. Mostrar el diagrama Mermaid del archivo `04_arquitectura_hexagonal.md`

### Frase de cierre:
> *"El diagrama en el documento muestra las tres capas bien diferenciadas. El dominio no depende de infraestructura — ese es el criterio excelente de la rúbrica."*

---

## 2. INTEGRACIÓN ENTRE MICROSERVICIOS — 20 puntos
**Archivo:** `entregables/RUBRICA/02_matriz_integracion_evidencias.md`

### Lo que dices:
> *"Este es el criterio de más peso: 20 puntos. Vamos a demostrarlo en vivo."*

> *"Tenemos 12 integraciones documentadas en la Matriz. Vamos a ejecutar el flujo completo de una compra y van a ver cómo los servicios se comunican en cadena."*

### Lo que muestras en pantalla — DEMO EN VIVO:

**Paso 1 — Login:**
1. **Ir a** `https://marcketplace-usc.vercel.app/login.html`
2. **Ingresar** email y contraseña de prueba
3. Mostrar en DevTools (F12 → Application → localStorage): `supabase.auth.token` guardado
4. Decir: *"El token JWT fue emitido por Supabase con RS256. Todos los servicios lo validan con la misma JWKS URL."*

**Paso 2 — Catálogo (integración Frontend → Eq7):**
1. **Ir a** `index.html` — mostrar productos cargados
2. Abrir DevTools → Network → buscar llamada a `marketplace-usc-catalogo.onrender.com/api/catalogo`
3. Mostrar respuesta JSON con los productos
4. Decir: *"Integración REAL: Frontend consume el catálogo de Equipo 7."*

**Paso 3 — Checkout (integración Frontend → Eq1 → M6):**
1. **Añadir producto al carrito** → ir a `checkout.html`
2. Señalar el desglose: subtotal, envío ($15.000 o gratis), **comisión 5%**
3. **Procesar orden** → mostrar en Network la llamada a `ordenes-thaliana.onrender.com/api/ordenes`
4. Mostrar respuesta con `orden_id`
5. Decir: *"Eq1 Órdenes crea la orden y llama a M6 Contabilidad para registrar la transacción con `monto_subtotal`."*

**Paso 4 — Seguimiento (integración Frontend → M5):**
1. **Ir a** `seguimiento.html` con el `orden_id` obtenido
2. Mostrar el estado actual del seguimiento
3. Abrir Network → mostrar llamada a `marketplace-usc-seguimiento.onrender.com/api/seguimiento/...`
4. Decir: *"Integración REAL entre Frontend y M5. El bug que teníamos aquí fue corregido — commit 998dc8d."*

**Paso 5 — Notificaciones (integración M5 → M3 → Frontend):**
1. **Ir a** la navbar → mostrar el badge de notificaciones
2. Network → llamada a `marketplace-usc-notificaciones.onrender.com/api/notificaciones/{userId}`
3. Decir: *"Cuando M5 cambia el estado a ENTREGADO, llama internamente a M3 para crear la notificación. El frontend la muestra en el badge."*

### Mostrar la Matriz:
4. **Abrir** `02_matriz_integracion_evidencias.md` en GitHub
5. Señalar cada fila de la tabla, especialmente la columna **Estado: REAL / MOCK**
6. Decir: *"Las únicas integraciones MOCK son la confirmación de inventario de Equipo 4 que tiene un problema de variable de entorno, y ya fue reportado."*

---

## 3. GESTIÓN ÁGIL DEL PRODUCTO — 10 puntos
**Archivo:** `entregables/RUBRICA/07_gestion_agil_backlog.md`

### Lo que dices:
> *"Usamos Scrum adaptado con 3 sprints de 2 semanas. El backlog tiene 17 historias de usuario priorizadas con MoSCoW. Vamos al documento."*

### Lo que muestras en pantalla:
1. **Abrir** `07_gestion_agil_backlog.md` en GitHub
2. Señalar la tabla **Product Backlog Priorizado** — mostrar MUST/SHOULD/COULD
3. Señalar la tabla de **Sprint 2** donde están los bugs corregidos como tareas
4. Señalar la tabla de **Impedimentos Registrados**
5. Decir: *"Registramos 6 impedimentos. 4 fueron resueltos por nosotros, incluyendo bugs en módulos de otros equipos. 2 siguen pendientes de Eq4 y Eq7, ya notificados."*

> *"Los acuerdos interequipos están firmados: el campo `monto_subtotal` que Eq1 debe enviar a M6, la URL correcta de seguimiento que Eq2 debe llamar, y la JWKS correcta."*

---

## 4. DISEÑO DE INTERFAZ UI — 5 puntos
*(Criterio menor — mostrar rápido)*

### Lo que dices:
> *"El frontend es HTML/CSS/JS puro, sin frameworks. Diseño consistente, navegación clara, estados visibles de error y éxito."*

### Lo que muestras en pantalla:
1. **Recorrer rápidamente** las páginas: `login.html` → `index.html` → `checkout.html` → `seguimiento.html`
2. Mostrar el **mensaje de error** al intentar hacer checkout sin login: *"Redirige a login — estado de error visible."*
3. Mostrar el **mensaje de éxito** al crear una orden
4. Mostrar que la **comisión se actualiza dinámicamente** al cambiar la cantidad en el carrito

---

## 5. EXPERIENCIA DE USUARIO UX — 10 puntos
*(Se demuestra durante el flujo de compra)*

### Lo que dices:
> *"El flujo extremo a extremo es: entrar → ver productos → añadir al carrito → checkout → pago → ver seguimiento → recibir notificación. Cada paso tiene validaciones y mensajes claros."*

### Lo que muestras en pantalla:
1. **Intentar checkout con carrito vacío** → mensaje de validación
2. **Pagar** → spinner de carga → mensaje "Orden creada exitosamente"
3. **Seguimiento** → estado del pedido legible (no un código críptico)
4. **Notificación** → al hacer clic en el badge, ver la lista de notificaciones con texto en español
5. Decir: *"El usuario nunca ve un ID UUID crudo — siempre texto legible."*

---

## 6. DISEÑO DE DATOS Y PERSISTENCIA — 10 puntos
**Archivo:** `entregables/RUBRICA/06_diseno_datos_persistencia.md`

### Lo que dices:
> *"Cada microservicio tiene su propia base de datos — no compartimos tablas. M5 tiene su propio proyecto Supabase, separado del central que usa M3 y M6. La comunicación es siempre vía API."*

### Lo que muestras en pantalla:
1. **Abrir** `06_diseno_datos_persistencia.md` en GitHub
2. Señalar el **SQL de M5** — mostrar el CHECK constraint en `estado` y el trigger `updated_at`
3. Señalar las **políticas RLS** — `auth.uid() = comprador_id`
4. Señalar el **diagrama ER** en ASCII
5. Señalar las **restricciones de integridad** — `comision = FLOOR(subtotal * 0.05)` como constraint SQL

> *"La integridad no depende de que el backend sea correcto — la BD rechaza datos incorrectos directamente."*

---

## 7. CONTRATOS API Y DOCUMENTACIÓN TÉCNICA — 15 puntos
**Archivo:** `entregables/RUBRICA/01_contratos_api_openapi.md`

### Lo que dices:
> *"Tenemos Swagger/OpenAPI activo en cada servicio. Vamos a ver M5 en vivo."*

### Lo que muestras en pantalla:
1. **Abrir en el navegador:** `https://marketplace-usc-seguimiento.onrender.com/docs`  
   → Mostrar la UI de Swagger con todos los endpoints
2. **Hacer un request desde Swagger:** `GET /health` → ver respuesta `{"status":"ok"}`
3. **Abrir:** `https://marketplace-usc-notificaciones.onrender.com/docs`
4. **Abrir:** `https://marketplace-usc-contabilidad.onrender.com/docs`
5. **Abrir** `01_contratos_api_openapi.md` en GitHub — mostrar tablas de endpoints, DTOs JSON
6. Señalar la sección **Compatibilidad Interequipos** — mostrar qué contratos se validaron con otros equipos

> *"El contrato versionado v1.0.1 de M5 incluye el fix del bug. Está documentado qué cambió y en qué commit."*

---

## 8. PATRONES DE DISEÑO Y BUENAS PRÁCTICAS — 5 puntos
**Archivo:** `entregables/RUBRICA/08_patrones_diseno.md`

### Lo que dices:
> *"Implementamos 5 patrones de diseño: Repository, Strategy, Observer, Facade e Idempotency. Voy a mostrar el más visible."*

### Lo que muestras en pantalla:
1. **Abrir** `08_patrones_diseno.md` en GitHub
2. **Señalar el Facade en config.js:** abrir en GitHub `frontend/js/config.js` → mostrar el objeto `SERVICES` con las 7 URLs y la función `getServiceUrl()`
3. **Señalar el Repository:** mostrar `domain/ports.py` con la clase abstracta
4. **Señalar el Strategy:** mostrar `EnvioGratis` vs `EnvioPago` en M6
5. Decir: *"El Observer está entre M5 y M3: cuando el estado cambia a ENTREGADO, M5 llama a M3 de forma no bloqueante."*

---

## 9. AUTENTICACIÓN CENTRALIZADA Y SEGURIDAD — 10 puntos
**Archivo:** `entregables/RUBRICA/05_autenticacion_seguridad.md`

### Lo que dices:
> *"La autenticación es centralizada en Supabase con JWT RS256. Todos los servicios validan el mismo token usando la JWKS pública."*

### Lo que muestras en pantalla — pruebas en Postman o DevTools:

**Prueba 1 — Sin token:**
1. Abrir DevTools → Console
2. Ejecutar:
   ```javascript
   fetch('https://marketplace-usc-seguimiento.onrender.com/api/seguimiento/test')
     .then(r => r.json()).then(console.log)
   ```
3. Mostrar respuesta **HTTP 401** → *"Sin token: rechazado."*

**Prueba 2 — Token válido:**
1. Copiar el token de localStorage: `localStorage.getItem('supabase.auth.token')`
2. Hacer el mismo fetch con `Authorization: Bearer <token>`
3. Mostrar respuesta **200** con datos

**Prueba 3 — Decodificar JWT:**
1. Ir a `jwt.io` en otra pestaña
2. Pegar el token → mostrar `app_metadata.role: "comprador"`
3. Decir: *"El rol viene SIEMPRE de `app_metadata`, no de `user_metadata`. Eso evita que el usuario se auto-asigne roles."*

4. **Abrir** `05_autenticacion_seguridad.md` → señalar la tabla de pruebas de seguridad (401, 403, XSS, SQL injection)

---

## 10. PRUEBAS V&V — 15 puntos
**Archivo:** `entregables/RUBRICA/03_pruebas_vyv_f08.md`

### Lo que dices:
> *"Tenemos casos de prueba F08 para todos los módulos propios. Positivos, negativos, integración y seguridad. Voy a ejecutar algunos en vivo."*

### Lo que muestras en pantalla — DEMO EN VIVO:

**CP-SEG-004 — El bug corregido (impacto máximo):**
1. Abrir `03_pruebas_vyv_f08.md` → señalar CP-SEG-004
2. Decir: *"Este caso era el más crítico. Antes retornaba HTTP 500. Acá está el commit que lo arregló."*
3. **Ir a GitHub** → commit `998dc8d` → mostrar el diff del fix en `services.py`
4. **Hacer la petición en Postman/DevTools:**
   ```
   GET https://marketplace-usc-seguimiento.onrender.com/api/seguimiento/comprador/{id}
   Authorization: Bearer <token>
   ```
5. Mostrar HTTP 200 (antes era 500)

**CP-SEG-005 — Estado inválido (negativo):**
1. Intentar `PATCH /api/seguimiento/{id}/estado` con `{"estado":"PERDIDO"}`
2. Mostrar HTTP 400 con mensaje descriptivo

**CP-CON-002 — Comisión 5%:**
1. En `checkout.html` con subtotal $150.000 → mostrar comisión $7.500
2. Decir: *"5% de 150.000 = 7.500. No sobre el total con envío."*

**Tabla de defectos:**
3. Señalar la tabla **Resumen de Defectos Encontrados y Corregidos** al final del documento
4. Decir: *"7 bugs documentados: 6 corregidos, 1 pendiente de Eq4."*

---

## 11. TRABAJO EN EQUIPO E INTEGRACIÓN INTEREQUIPOS — 10 puntos
**Archivo:** `entregables/RUBRICA/10_trabajo_equipo_sustentacion.md`

### Lo que dices:
> *"Publicamos contratos con 3 equipos: Eq1, Eq2, Eq4 y Eq7. Corregimos código en Eq1 y Eq2, y les enviamos los archivos. Registramos cada bloqueo con responsable y estado."*

### Lo que muestras en pantalla:
1. **Abrir** `10_trabajo_equipo_sustentacion.md` → sección **Acuerdos de Contrato Interequipos**
2. Señalar el fix de Eq2 `marketplace-integrations.js` línea 115
3. Señalar el fix de Eq1 `main.py` línea 644
4. Señalar la tabla **Registro de Comunicación Interequipos** — los mensajes enviados
5. Señalar la tabla **Bloqueos Registrados** con columna "Equipo causante" y "Resolución"

> *"El criterio excelente dice: cumple acuerdos, publica contratos, participa en pruebas cruzadas, avisa bloqueos y registra responsables. Tenemos evidencia de todo eso en este documento."*

---

## 12. DESPLIEGUE CLOUD Y DEVOPS — 10 puntos
**Archivo:** `entregables/RUBRICA/09_despliegue_cloud_devops.md`

### Lo que dices:
> *"Todos los servicios están desplegados en Render y el frontend en Vercel. El deploy es automático en cada push a `main`."*

### Lo que muestras en pantalla:
1. **Abrir** `https://marketplace-usc-seguimiento.onrender.com/health` en el navegador → `{"status":"ok"}`
2. **Abrir** `https://marketplace-usc-notificaciones.onrender.com/health` → `{"status":"ok"}`
3. **Abrir** `https://marketplace-usc-contabilidad.onrender.com/health` → `{"status":"ok","commission_rate":"5.0%"}`
4. **Ir a GitHub** → mostrar la lista de commits y la carpeta `entregables/RUBRICA/`
5. Señalar commit `e181077` — *"Este commit subió los 10 entregables: 1.941 líneas."*
6. **Abrir** `09_despliegue_cloud_devops.md` → mostrar tabla con 9 servicios en producción y el `docker-compose.yml`

---

## CIERRE Y SUSTENTACIÓN — 15 puntos

### Lo que dices:
> *"El sistema está completamente operativo en producción. Tenemos 7 servicios activos con health checks, un frontend funcional en Vercel, integraciones REALES entre los módulos y todos los entregables documentados en GitHub."*

> *"Lo que quedó como MOCK es solo el confirmador de pago de Eq4, que ya fue notificado. El resto del flujo de compra funciona de punta a punta."*

### Preguntas que pueden hacerte — Respuestas listas:

**¿Por qué `app_metadata` y no `user_metadata` para el rol?**
> *"Porque `user_metadata` puede ser modificado por el propio usuario desde el frontend usando la API de Supabase. `app_metadata` solo puede ser modificado por el service role en el backend. Si usáramos `user_metadata`, cualquier usuario podría auto-asignarse rol de admin."*

**¿Qué pasó con el bug del HTTP 500 en M5?**
> *"El endpoint de listar seguimientos por comprador llamaba `.order('created_at', desc=True)` que PostgREST de Supabase rechaza. Lo eliminamos y añadimos un try/except para devolver lista vacía en caso de error. Está en commit 998dc8d."*

**¿Por qué el escrow es de 72 horas?**
> *"Protege al comprador: si el producto llega dañado o no llega, tiene 72 horas para disputar antes de que los fondos pasen al vendedor. Es una práctica estándar de e-commerce."*

**¿Cómo saben que la comisión es correcta?**
> *"La calculamos como `int(monto_subtotal * 0.05)`. Con subtotal $150.000 → $7.500. No sobre el total ($165.000 con envío) porque la comisión es solo sobre el valor de los productos, sin cargos de logística. Además hay un CHECK constraint en la BD que lo valida."*

**¿Cómo funciona la comunicación entre M5 y M3?**
> *"Cuando M5 actualiza el estado a ENTREGADO, hace un POST HTTP interno a M3 con el usuario_id del comprador. Si M3 está caído, M5 registra el error en log pero no falla — la notificación es un efecto secundario no bloqueante."*

**¿Qué es la arquitectura hexagonal en términos simples?**
> *"El corazón del servicio —las reglas de negocio— no sabe cómo se guarda la información ni cómo le llegan los requests. Solo conoce objetos de dominio. Los 'adaptadores' son los traductores: uno convierte HTTP en objetos, otro convierte objetos en SQL. Si cambias la base de datos, solo cambias el adaptador."*

---

## ORDEN RECOMENDADO EN PRESENTACIÓN (25 min)

| Tiempo | Sección | Puntaje |
|--------|---------|---------|
| 0:00 – 0:30 | Apertura + abrir página | — |
| 0:30 – 3:00 | **DEMO vivo** del flujo completo (login→compra→seguimiento→notif) | Integración 20pts + UX 10pts |
| 3:00 – 5:00 | Matriz de integración — mostrar tabla + estados REAL/MOCK | 20pts |
| 5:00 – 7:00 | Pruebas V&V — bug corregido + casos F08 en vivo | 15pts |
| 7:00 – 9:00 | Contratos API — Swagger docs en vivo | 15pts |
| 9:00 – 11:00 | Sustentación — contratos interequipos, bloqueos | 25pts |
| 11:00 – 13:00 | Arquitectura Hexagonal — carpetas en GitHub | 10pts |
| 13:00 – 15:00 | Autenticación — JWT decode + 401/403 en vivo | 10pts |
| 15:00 – 16:00 | Datos y Persistencia — SQL + RLS | 10pts |
| 16:00 – 17:00 | Backlog ágil — HUs y sprints | 10pts |
| 17:00 – 18:00 | Despliegue — health checks en vivo + commits | 10pts |
| 18:00 – 19:00 | Patrones de diseño + UI rápida | 10pts |
| 19:00 – 25:00 | Preguntas de sustentación individual | 15pts |

> **Tip:** Empieza siempre con la DEMO viva — es lo más impactante y muestra que el sistema FUNCIONA. Los documentos son el respaldo de lo que ya vieron funcionar.
