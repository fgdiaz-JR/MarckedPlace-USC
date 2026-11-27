# Guión de Presentación — Equipo 7: Catálogo
## Marketplace USC · marketplace-usc-catalogo.onrender.com

---

## 1. ¿Qué hace este módulo y por qué existe?

En un marketplace con múltiples vendedores, el catálogo no es simplemente una lista de productos: es la **vitrina unificada** de toda la plataforma. El Equipo 7 construye y mantiene esta vitrina centralizada, sincronizando los productos desde el Equipo 4 (que es la fuente de verdad del inventario) y exponiendo una API optimizada para la búsqueda y navegación del comprador.

**¿Por qué existe el catálogo si Equipo 4 ya tiene los productos?**
El Equipo 4 (Inventario) está optimizado para operaciones de stock: reservar, confirmar, liberar. Su API está diseñada para ser llamada por otros backends. El Equipo 7 (Catálogo) está optimizado para el comprador: búsqueda por categoría, filtros, productos destacados. Son responsabilidades distintas que justifican servicios distintos.

Adicionalmente, el catálogo puede enriquecer los datos con información adicional (reseñas, categorías personalizadas, posicionamiento) sin modificar la lógica de inventario.

---

## 2. Tecnología y diseño

Construido en FastAPI con su propia base de datos. Los datos se obtienen de Equipo 4 mediante el endpoint `POST /api/catalogo/sincronizar`, que actúa como un proceso de **ETL** (Extract, Transform, Load):

```
EXTRACT:  GET https://marketplace-equipo4.onrender.com/api/productos
TRANSFORM: Adapta los campos al esquema del catálogo (añade metadata, normaliza)
LOAD:      Inserta o actualiza en la base de datos propia del catálogo
```

**¿Por qué sincronizar en lugar de consultar Equipo 4 en tiempo real?**
Si el catálogo consultara Equipo 4 en cada petición, habría una dependencia directa en tiempo real. Si Equipo 4 está caído o lento, el catálogo también lo estaría. Con la sincronización, el catálogo tiene su propia copia de los datos y puede responder aunque Equipo 4 no esté disponible temporalmente.

---

## 3. Endpoints y cómo funcionan

### Listar el catálogo (el más usado)

```
GET /api/catalogo
      ↓
Devuelve todos los productos del catálogo con:
{
  "id": "uuid",
  "nombre": "Audífonos Bluetooth",
  "precio": 85000,
  "descripcion": "Audífonos inalámbricos con cancelación de ruido",
  "imagen_url": "https://...",
  "categoria": "Electrónica",
  "stock": 15,
  "vendedor_id": "uuid"
}
```

### Producto específico

```
GET /api/catalogo/{id}
      ↓
Devuelve el detalle completo de un producto.
Útil para la página de detalle de producto antes de agregar al carrito.
```

### Sincronización (operación administrativa)

```
POST /api/catalogo/sincronizar
      ↓
El módulo:
  1. Llama a GET https://marketplace-equipo4.onrender.com/api/productos
  2. Para cada producto:
     - Si ya existe en el catálogo: actualiza precio, stock, descripción
     - Si no existe: inserta como nuevo
  3. Devuelve resumen: { sincronizados: 25, nuevos: 3, actualizados: 22 }
```

---

## 4. Estrategia de fallback en el Frontend

El Frontend no depende de un único proveedor de catálogo. Tiene tres capas de respaldo:

```javascript
async function cargarProductos() {
  // Capa 1: Equipo 4 (Inventario) — más directo y actualizado en stock
  try {
    const res = await fetch(CONFIG.services.inventory + "/productos");
    if (res.ok) return await res.json();
  } catch {}

  // Capa 2: Equipo 7 (Catálogo) — datos enriquecidos
  try {
    const res = await fetch(CONFIG.services.catalog + "/catalogo");
    if (res.ok) return await res.json();
  } catch {}

  // Capa 3: Supabase directo — último recurso
  return await API.supabaseTable("productos", "?order=creado_en.desc");
}
```

**Por qué tres capas:** Alta disponibilidad. Si cualquier servicio falla, la plataforma sigue mostrando productos. Esto es especialmente importante en el contexto académico donde los servicios en Render pueden "dormir" por inactividad (plan gratuito) y tomar 30-60 segundos en despertar.

---

## 5. Interconexiones

```
← EQUIPO 4 es la fuente de datos:
   GET https://marketplace-equipo4.onrender.com/api/productos
   (llamado durante la sincronización)

← FRONTEND consume el catálogo:
   GET /api/catalogo        → catalog.html (segunda opción de fallback)
   GET /api/catalogo/{id}   → detalle de producto

No llama a ningún otro módulo (es un servicio receptor de datos, no orquestador).
```

---

## 6. Por qué la ruta es `/api/catalogo` y no `/api/productos`

La nomenclatura refleja el propósito del servicio. `/api/productos` lo usa Equipo 4 porque gestiona los productos como entidades de inventario. `/api/catalogo` lo usa Equipo 7 porque expone una vista del catálogo (puede incluir productos de múltiples fuentes, filtrados, ordenados). Esta separación de nomenclatura hace explícita la diferencia de responsabilidades.

---

## 7. URL de producción

- **API:** https://marketplace-usc-catalogo.onrender.com
- **Docs:** https://marketplace-usc-catalogo.onrender.com/docs
- **Raíz:** https://marketplace-usc-catalogo.onrender.com/ → `{"service":"catalogo","status":"ok"}`

> **Nota:** El endpoint `/health` no está implementado en este módulo. La verificación de vida se hace consultando la raíz `/`.
