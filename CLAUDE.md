# Notas al margen: página personal de Agustín

Sitio estático hecho con Quarto (`quarto` 1.10, ya instalado). Reemplaza el borrador que estaba en Notion.

## Estructura

- `_quarto.yml`: configuración, barra de navegación, tema. `estilo.scss`: tipografía y colores.
- `index.qmd`: portada (bienvenida + últimas entradas).
- `sobre-mi.qmd`, `recomendaciones.qmd` (libros y podcasts, Markdown simple).
- `reflexiones/` y `curiosidades/`: una entrada por archivo `.qmd`; el `index.qmd` de cada carpeta las lista solo.
- `img/`: imágenes.

## Convenciones

- Escribir en castellano rioplatense (voseo), con la voz de Agustín. No reescribir su estilo: corregir ortografía y tildes, y proponer cambios de fondo antes de hacerlos.
- Cada entrada lleva `title`, `date` (AAAA-MM-DD) y `description` en el encabezado.
- `draft: true` = borrador: se ve en la vista previa con el perfil `borrador` pero no se publica (`draft-mode: gone`).
- Lo que falta completar va en comentarios `<!-- Pendiente: ... -->`, que no se ven en la página.
- Matemática con `$...$` y `$$...$$` (KaTeX).
- No inventar datos personales ni opiniones de Agustín: si falta algo, dejar un `Pendiente`.

## Comandos

- Vista previa con borradores: `quarto preview --profile borrador --port 4321 --no-browser` (configurado en `.claude/launch.json`; el perfil está en `_quarto-borrador.yml`).
- Construir: `quarto render` (sale en `_site/`, que no se versiona).
- Publicar: push a `main` del repo `agustinpatxot/agustinpatxot.github.io` (público). La Action `.github/workflows/publicar.yml` construye y publica en https://agustinpatxot.github.io en un par de minutos. Ojo: el repo es público, así que los borradores se leen en el código aunque no salgan en la página.
- La historia previa del repo (commits de dic 2025) es un intento anterior con Jekyll; quedó reemplazado.
