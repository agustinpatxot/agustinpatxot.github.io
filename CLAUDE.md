# Notas al margen: página personal de Agustín

Sitio estático hecho con Quarto (`quarto` 1.10, ya instalado). Reemplaza el borrador que estaba en Notion y **imita su diseño**: portada a todo el ancho, tipografía de Notion, columna angosta, enlaces a páginas con ícono 📄. Agustín quiere que se mantenga fiel a esa estética.

## Estructura

- `_quarto.yml`: configuración, barra de navegación, tema. `estilo.scss`: estética tipo Notion.
- `_partials/title-block.html`: título grande + portada opcional (`cover: /img/archivo.jpg` en el encabezado de la página).
- `_partials/lista-notion.ejs`: plantilla de listado estilo Notion (usada en `reflexiones/index.qmd` y `curiosidades/index.qmd`).
- `index.qmd`: portada, armada como el índice de Notion (secciones con divisores y enlaces 📄).
- `sobre-mi.qmd` (dos columnas: texto y foto), `tesis.qmd`, `lecturas.qmd` (con portada), `podcasts.qmd`.
- `reflexiones/` y `curiosidades/`: una entrada por archivo `.qmd`, ordenadas por el campo `orden` (el orden de Notion).
- `img/`: imágenes (se copian al sitio por `resources` en `_quarto.yml`). A las fotos sacarles los metadatos EXIF antes de subirlas.

## Convenciones

- Escribir en castellano rioplatense (voseo), con la voz de Agustín. No reescribir su estilo: corregir ortografía y tildes, y proponer cambios de fondo antes de hacerlos.
- Cada entrada lleva `title`, `orden`, `date` (AAAA-MM-DD) y `description` en el encabezado (fecha y descripción no se muestran en la página, como en Notion).
- `draft: true` = borrador: se ve en la vista previa con el perfil `borrador` pero no se publica (`draft-mode: gone`).
- Lo que falta completar va en comentarios `<!-- Pendiente: ... -->`, que no se ven en la página.
- Enlace a página estilo Notion: `[[📄]{.icono}[Título]{.texto}](ruta.qmd){.notion-page-link}` dentro de `::: {.notion-links}`.
- Matemática con `$...$` y `$$...$$` (KaTeX).
- No inventar datos personales ni opiniones de Agustín: si falta algo, dejar un `Pendiente`.
- El original en Notion (workspace `agustinpatxot`, página «Notas al margen») se puede leer con Claude in Chrome; la API interna `/api/v3/loadCachedPageChunkV2` devuelve el contenido completo (ecuaciones, columnas, citas) mejor que el texto visible.

## Comandos

- Vista previa con borradores: `quarto preview --profile borrador --port 4321 --no-browser` (configurado en `.claude/launch.json`; el perfil está en `_quarto-borrador.yml`). Si se cambia `_quarto.yml`, reiniciarla.
- Construir: `quarto render` (sale en `_site/`, que no se versiona).
- Publicar: push a `main` del repo `agustinpatxot/agustinpatxot.github.io` (público). La Action `.github/workflows/publicar.yml` construye y publica en https://agustinpatxot.github.io en un par de minutos. Ojo: el repo es público, así que los borradores se leen en el código aunque no salgan en la página.
- La historia previa del repo (commits de dic 2025) es un intento anterior con Jekyll; quedó reemplazado.
