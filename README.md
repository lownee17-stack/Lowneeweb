# Lownee · Cuadros decorativos

Sitio web estático (HTML + CSS + JS, sin dependencias ni paso de compilación).
Todo vive en `index.html`: estilos, código e imágenes incrustadas.

## Publicar en GitHub Pages
1. Sube esta carpeta a un repositorio nuevo (rama `main`).
2. En GitHub: **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
3. En unos minutos queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

También funciona abriendo `index.html` con doble clic.

## Panel de administración (oculto)
- Atajo: `Ctrl + Shift + A` (Mac: `Cmd + Shift + A`) o `Alt + Shift + A`.
- PIN por defecto: `1989` (constante `ADMIN_PIN` dentro de `index.html`).
- Pestañas: **Catálogo y Hero**, **Planes y medidas**, **Llaveros**, **Finanzas**.
- Los datos se guardan en el `localStorage` del navegador donde edites.
  Usa **Exportar JSON** para respaldarlos e **Importar JSON** para pasarlos a otro equipo.

> El PIN es del lado del navegador: evita curiosos, no es seguridad real.

## Publicar cambios para todos los visitantes (Vercel / GitHub Pages)
Los cambios del Admin se guardan solo en tu navegador. Para publicarlos:
1. Haz tus cambios en el Admin (cuadros, precios, textos del Hero, planes).
2. Pulsa **Exportar data.json (publicar)**.
3. En GitHub, reemplaza el archivo `data.json` de la raíz del repo con el descargado (commit en `main`).
4. Vercel / Pages redespliega solo y todos ven los cambios (si no, `Ctrl+Shift+R`).

Notas:
- `data.json` es **público**: incluye catálogo, planes y textos, **nunca las finanzas**.
- Al publicar un `data.json` nuevo, este reemplaza lo que tengas sin publicar en el Admin del navegador
  (las finanzas no se tocan). Usa **Exportar JSON (respaldo)** si quieres guardar algo antes.
- Las imágenes subidas desde el Admin viajan dentro de `data.json`; se comprimen a 900px.

## Cambios rápidos en el código
| Qué | Dónde (buscar en `index.html`) |
|---|---|
| Número de WhatsApp, Instagram | `LOWNEE_CONFIG` |
| Imágenes del Hero | `HERO_IMAGES` (copia de la imagen en `assets/hero-collage.webp`) |
| Colores por nivel (Básico/Medio/Pro) | `TIERS` |
| PIN del admin | `ADMIN_PIN` |
| Productos, planes y precios | `data.json` (o `function DEF()` como respaldo) |

## Pendiente recomendado
- Crear `assets/img/og-lownee.jpg` (1200×630) y poner la URL completa en `og:image` para las vistas previas al compartir.
