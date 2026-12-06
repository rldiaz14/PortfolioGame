AGENTS.md — PortfolioGame
1. Propósito y alcance
Este archivo establece las instrucciones de trabajo para Codex en el repositorio PortfolioGame. El objetivo inmediato es integrar correctamente el GamePortfolio HUD diseñado en Adobe Illustrator en la página principal de un portafolio profesional de Game Development e AI Engineering, preservando la arquitectura y el contenido existente.

La implementación estática actual ya existe. No iniciar un sitio nuevo ni reemplazar el diseño completo. Primero verificar el estado real del repositorio, después corregir de forma incremental y comprobable.
- Idioma de comunicación, planificación e informes: español. Conservar el contenido del sitio en inglés.
- Entorno del usuario: Windows, CMD; repositorio habitual C:\Users\rldia\Documents\PortfolioGame. Usar comandos adecuados al entorno real de ejecución.
- Trabajar por fases numeradas y pasos pequeños. Priorizar calidad, trazabilidad y compatibilidad, no cantidad de cambios.
- La autorización para crear este documento no equivale a autorización para implementar todas sus propuestas. Cuando el usuario indique una fase o una corrección concreta, ejecutar solo ese alcance. No pasar a otra fase ni hacer refactorizaciones independientes sin autorización.
2. Reglas de trabajo obligatorias
1. Antes de editar, revisar git status --short, los archivos relevantes y las diferencias locales. Si existe otro AGENTS.md aplicable, respetar sus instrucciones y no borrar documentación útil.
2. No descartar cambios previos del usuario ni de otros agentes. No usar comandos destructivos, git reset --hard, git clean -fd, ni sobrescribir archivos que contengan cambios ajenos. No hacer commit, push, despliegue ni instalar dependencias sin autorización.
3. Presentar el objetivo del paso, archivos afectados, motivo y criterios de aceptación. Si el usuario ya autorizó expresamente la corrección, ejecutarla y verificarla; de lo contrario, solicitar autorización antes de modificar archivos.
4. Conservar el diseño del SVG, las fuentes, los colores globales y las secciones no relacionadas con el HUD. No rediseñar navegación, tarjetas, About, Skills, Projects, Contact ni páginas individuales de proyectos como efecto secundario.
5. Evitar modificaciones masivas, nuevas dependencias, cambios de nombres o rutas, migraciones de Sass y cambios de configuración sin una necesidad demostrada y autorización.
6. Verificar cada cambio antes de avanzar: inspección del diff, compilación cuando esté disponible y pruebas visuales o funcionales pertinentes. No declarar éxito en pruebas no ejecutadas.
7. Distinguir en los informes: hechos confirmados, inferencias, propuestas, cambios realizados y comprobaciones pendientes. Si una parte de este documento difiere del repositorio actual, prevalece el estado comprobado del repositorio; informar la discrepancia antes de decidir cómo proceder.
8. No incluir credenciales ni información privada innecesaria en documentación, registros o commits.
3. Estado inicial documentado — Fase 01
La auditoría manual se hizo a partir de listados CMD y contenido de archivos proporcionados por el usuario. No constituye una inspección directa del repositorio, compilación ni prueba de navegador. Verificar que estos datos sigan vigentes.
3.1 Estructura observada
PortfolioGame/
├── .github/                 [contenido no inspeccionado]
├── .gitignore
├── .jekyll-cache/            [generado]
├── .sass-cache/              [generado]
├── assets/
│   ├── css/
│   │   └── main.scss
│   └── image/
│       └── hud/
│           └── SVG/
│               └── GamePortfolio.svg
├── docker-compose.yaml
├── Dockerfile
├── favicon.ico
├── Gemfile
├── Gemfile.lock
├── index.md
├── portfolio/
│   └── index.html
├── _config.yml
├── _config_docker.yml
├── _data/
│   ├── contact_links.yml
│   ├── navigation.yml
│   └── portfolio.yml
├── _includes/
│   ├── contact-links.html
│   ├── footer.html
│   ├── nav.html
│   └── contact-icons/
│       ├── email.svg
│       ├── github.svg
│       ├── linkedin.svg
│       └── orcid.svg
├── _layouts/
│   ├── default.html
│   └── portfolio.html
├── _pages/
│   ├── about.md
│   ├── contact.md
│   └── skills.md
├── _portfolio/
│   ├── project-1.md
│   ├── project-2.md
│   └── project-3.md
├── _sass/
│   ├── hero.scss
│   ├── _about.scss
│   ├── _base.scss
│   ├── _contact.scss
│   ├── _nav.scss
│   ├── _projects.scss
│   ├── _skills.scss
│   └── _variables.scss
└── _site/                    [generado]
No editar _site, .jekyll-cache ni .sass-cache como fuente. No asumir que existe assets/js/, _includes/hud.html o _sass/_hud.scss: no figuraban en el inventario inicial.
3.2 Configuración Jekyll confirmada
- Título del sitio: Ramon L. Diaz - Game Developer.
- URL: https://rldiaz14.github.io; baseurl: /PortfolioGame.
- Markdown: Kramdown. _pages está incluido explícitamente.
- Plugins: jekyll-feed, jekyll-sitemap.
- Colección portfolio: output: true; permalink /:collection/:path/.
- Sass: sass_dir: _sass, style: compressed.
- Bootstrap 5.3.3 desde CDN (CSS y bundle JS).
- Existen archivos Docker y Gemfile, pero sus contenidos/versiones no se han verificado. No asumir el método de arranque o instalar componentes hasta inspeccionarlos.
- Mantener compatibilidad con el baseurl; usar relative_url en rutas nuevas de recursos del sitio. No cambiar _config.yml para resolver un problema local de maquetación.
3.3 Plantillas, páginas y componentes
Archivo	Función y dependencia verificadas
_layouts/default.html	HTML completo; Bootstrap CSS, Google Fonts, main.css, nav, content y footer.
_layouts/portfolio.html	HTML completo independiente; Bootstrap CSS, main.css, nav, título/tags, marcador multimedia, contenido en col-md-8 y footer. No hereda default.
index.md	Usa layout default; Hero, About, Skills, Projects, Contact. HUD actual directamente en Hero. Tres tarjetas de proyectos manuales.
portfolio/index.html	Catálogo independiente con Front Matter vacío; recorre site.portfolio. Usa nav y footer. Rutas con /PortfolioGame literal.
_includes/nav.html	Navbar Bootstrap navbar-expand-lg fixed-top; enlaces de site.data.navigation, marca RLD.dev, Academic Site.
_includes/footer.html	Footer, Bootstrap bundle 5.3.3 e IntersectionObserver para .fade-in.
assets/css/main.scss	Entrada de compilación Sass con Front Matter.
_data/navigation.yml	Referenciado desde nav; contenido todavía no inspeccionado.


No asumir que portfolio.yml alimenta el catálogo: el código observado usa site.portfolio. Los Front Matter de los proyectos y las páginas _pages quedan por verificar si resultan relevantes.
3.4 Orden real de Sass
@import 'variables';
@import 'base';
@import 'nav';
@import 'about';
@import 'skills';
@import 'projects';
@import 'contact';
@import 'hero';
hero.scss no tiene prefijo _; conservar su nombre. hero.scss y _base.scss también importan variables. No eliminar esas importaciones automáticamente ni migrar a @use sin evaluar compatibilidad y alcance.
3.5 Identidad visual global confirmada
Variable	Valor
$bg	#080c10
$bg2	#0d1218
$bg3	#121820
$accent	#00e5ff
$accent2	#7c3aed
$accent3	#f97316
$text	#c8d6e5
$muted	#607080
$border	rgba(0,229,255,0.15)
$card-bg	rgba(13,18,24,0.9)
$mono	Share Tech Mono, monospace
$sans	Barlow, sans-serif
$display	Barlow Condensed, sans-serif

3.6 Cierre de la Fase 01 — Paso 1.5.3

**Estado: Fase 01 completada.**

- Evidencia local: registro del contenedor `portfoliogame-phase-01-validated-1b0daea5`, finalizado con código 0. El registro confirma `BUNDLE_FROZEN=true`, Ruby 3.2.11, Bundler 4.0.10 y Jekyll 4.4.1.
- Las compilaciones de producción (`baseurl` `/PortfolioGame`) y Docker (`baseurl` vacío) finalizaron correctamente con las 37 dependencias originales fijadas en `Gemfile.lock`. En ambas salidas, la portada, `main.css` y `GamePortfolio.svg` respondieron HTTP 200.
- En ambas salidas, `AGENTS.md` quedó excluido y devolvió HTTP 404. El SVG generado coincidió byte por byte con el original.

**Siguiente etapa: Fase 02 — Construcción del componente GamePortfolio HUD.** Su inicio requiere autorización específica.

4. Cierre de la Fase 02 — Construcción del componente GamePortfolio HUD

**Estado: Fase 02 completada.**

- `index.md` integra `_includes/hud.html` una sola vez. El HTML de ambas compilaciones contiene una única instancia dentro de `#hero`, con el mismo marcado y atributos que en la Fase 01.
- La regla `#hero .hero-hud` se mantiene en `_sass/_hud.scss` y aparece una sola vez en el CSS compilado. Sus declaraciones, los estilos de ambos botones y el resto del CSS coinciden con la referencia de la Fase 01.
- Las compilaciones de producción (`baseurl` `/PortfolioGame`) y Docker (`baseurl` vacío) pasaron con Ruby 3.2.11, Bundler 4.0.10, `BUNDLE_FROZEN=true` y Jekyll 4.4.1. El contenedor de auditoría `portfoliogame-phase-02-audit-48516e6f` registró ambos resultados. `Gemfile.lock` quedó intacto y ambos SVG generados coincidieron byte por byte con el original.
- `git diff --check` terminó con código 0. Git advierte de una futura conversión LF a CRLF en `.gitignore`. La advertencia no bloquea el cierre.

**Fase 03 pendiente de autorización.**

5. Fase 03 — Implementación 01: HUD Container

**Estado: técnicamente validada. Checkpoint 01 (`20372dd`) publicado en `origin/feature/hud-integration`.**

Rama `feature/hud-integration`, con `c4c01e6` como commit base.

- `index.md` contiene una sola instancia de `.hud-container` dentro de `#hero`. La inclusión de `_includes/hud.html` coloca `.hero-hud` como hijo directo del contenedor en ambas salidas HTML.
- `_sass/_hud.scss` define `position: relative`, `display: block`, `width: 100%`, `max-width: 1920px` y `margin-inline: auto` para el contenedor. El marco conserva `position: relative`, `width: 100%` y `height: auto`. El límite de ancho produce un marco máximo de **1920 × 600 px** y conserva la proporción **16:5**. El alto del contenedor incluye el margen inferior del marco.

| Medición en el navegador | Contenedor (ancho × alto) | Marco (ancho × alto) |
| --- | --- | --- |
| Prueba manual (valores redondeados) | 932 × 322 px | 932 × 291 px |
| Reproducción de la auditoría | 932 × 322,05 px | 932 × 291,25 px |
| Ventana amplia en la auditoría | 1920 × 640 px | 1920 × 600 px |

La auditoría confirmó `position: relative` en ambos elementos. La medición manual también registró `correctOffsetParent: true`.

- Los SVG generados coinciden byte por byte con el SVG de `c4c01e6`. La única diferencia con el archivo local son los finales de línea LF/CRLF. La comparación tras normalizarlos fue idéntica y la observación es no bloqueante.
- Pages (`/PortfolioGame/`) y Docker (`/`) compilaron correctamente con Jekyll 4.4.1, Ruby 3.2.11, Bundler 4.0.10 y `BUNDLE_FROZEN=true`. La validación partió de una copia de `c4c01e6` a la que se aplicaron solo los dos archivos de esta implementación.
- La portada conserva los textos, los botones y las demás secciones. El CSS restante y las otras siete páginas HTML coinciden con el commit base. Los cambios locales pendientes de contacto quedaron fuera de la validación.
- `git diff --check c4c01e6 -- index.md _sass/_hud.scss` terminó con código `0`.

**Incidente de regeneración.** Durante la prueba manual, Jekyll incorporó los cambios tras reiniciar el servicio Docker. La causa de la falta de regeneración automática queda pendiente de determinar.

**Implementación 02 — HUD Identity pendiente de autorización.**

6. Fase 03 — Implementación 02: HUD Identity

**Estado: técnicamente validada. Checkpoint 02 (`8091003`) publicado en `origin/feature/hud-integration`.**

Rama `feature/hud-integration`, con `20372dd` como commit de referencia.

- `index.md` integra una única `.hud-identity` como hija directa de `.hud-container`, junto a `.hero-hud`. Agrupa la etiqueta, el nombre y el subtítulo existentes.
- `_sass/_hud.scss` centra la identidad con Flexbox y fija la etiqueta en 9 px, el nombre en 36 px y el subtítulo en 10 px. El apellido se muestra en línea y el cursor mide 5 × 12 px.
- Por debajo de 992 px, la identidad tiene `position: relative`, ocupa el ancho del contenedor y queda debajo del SVG. Desde 992 px, usa `position: absolute`, `top: 50%`, `left: 50%`, `transform: translate(-50%, -50%)` y un ancho de 34,375 %. El marco queda en `z-index: 1` y la identidad en `z-index: 2`. La desviación medida respecto al centro del SVG fue de 0 px en ambos ejes en escritorio.
- Las pruebas en 390, 768, 991, 992, 1024, 1440 y 1920 px confirmaron el cambio de disposición en 992 px y la proporción 16:5 del marco. No se observaron desbordamientos, recortes ni cruces del texto con las piezas del SVG.
- El SVG generado en ambas compilaciones coincide byte por byte con el de `20372dd`. La copia local difiere únicamente en los finales de línea LF/CRLF, una observación no bloqueante.
- Se conservaron los textos, las etiquetas, los destinos y los estilos de los botones, junto con las demás secciones. En ambas salidas, las otras siete páginas HTML coincidieron byte por byte con la referencia. Los cambios locales pendientes de contacto quedaron fuera de la validación.
- Pages (`/PortfolioGame/`) y Docker (`/`) compilaron correctamente con Jekyll 4.4.1, Bundler 4.0.10 y `BUNDLE_FROZEN=true`. Se verificó que la corrección manual posterior en `index.md` solo quitó los espacios sobrantes detectados en la línea 20. `git diff --check 20372dd -- index.md _sass/_hud.scss` terminó con código `0`.

**Observaciones pendientes**

- Fase 04. Refinar el tamaño y el contraste de la etiqueta y del subtítulo, especialmente el subtítulo gris sobre el fondo azul oscuro. Evaluar tipografía adaptable, el tamaño relativo de la identidad en marcos amplios y la transición de disposición entre 991 y 992 px.
- Regeneración de Jekyll. Se reportó que el problema de regeneración automática volvió a ocurrir. La causa sigue sin determinarse. La auditoría usó una compilación aislada y no volvió a probar el servicio con la vigilancia de archivos activa.

**Fase 04 pendiente de autorización.**

7. Fase 04 — Implementación 01. Tipografía y arquitectura adaptable del HUD

**Estado: implementación completada y validada técnicamente. Veredicto: PASS WITH OBSERVATIONS.**

Paso 4.1.10. Rama `feature/hud-integration`. Checkpoint de referencia `8091003`.

7.1 Arquitectura y tipografía

- CSS Grid proporcional sustituye el posicionamiento absoluto de la identidad. El HUD conserva `GamePortfolio.svg` como una sola imagen, con `viewBox` de 1920 × 600 y proporción 16:5.
- Desde 992 px, las columnas son `21fr / 22fr / 21fr` y las filas `71fr / 158fr / 71fr`. El SVG abarca toda la cuadrícula y la identidad ocupa la celda central. Su área segura es de 660 × 316 unidades del SVG.
- Por debajo de 992 px, el Grid usa tres filas automáticas. `display: contents` deja que la etiqueta ocupe la fila superior, que el nombre se superponga al centro del SVG y que el subtítulo quede debajo. El nombre queda dentro del marco en ambas disposiciones.
- Las propiedades `--hud-*` centralizan tamaños, espaciado y cursor. Las unidades `cqi` escalan según el ancho del contenedor. El nombre usa `min(6.1875cqi, 5rem)` en móvil y `min(18cqi, 5rem)` en escritorio. `min()` limita los tamaños máximos y `clamp()` acota la etiqueta y el subtítulo en móvil. El cursor escala con el nombre y mide `0.087em × 0.312em`.
- El subtítulo usa la variable Sass existente `$text` (`#c8d6e5`). El contraste calculado es 10,54:1 sobre el azul del SVG y 13,27:1 sobre el fondo base de la página.

7.2 Evidencia de validación

- Las pruebas manuales reportadas y la auditoría independiente de Codex abarcaron 320, 390, 768, 991, 992, 1012, 1440 y 1920 píxeles CSS. Las mediciones independientes confirmaron la geometría 16:5, la transición automática en 992 px y el nombre en una línea dentro de la zona central en los ocho anchos.
- La inspección en el navegador integrado confirmó las capas y la composición del HUD en las vistas examinadas. El nombre resultó pequeño a 320 px y la etiqueta y el subtítulo cambiaron de tamaño al pasar de 991 a 992 px. Quedan pendientes las pruebas en otros motores, con zoom real y con aumento de fuente.
- El marcado permanente de `#hero` y `_includes/hud.html` carece de estilos temporales en línea. El SVG local y las dos salidas compiladas coinciden byte por byte con el SVG de `8091003`.
- La validación del paso 4.1.9.6 compiló la configuración de desarrollo Docker (ruta base vacía) y la configuración de producción Pages (`/PortfolioGame/`) con código de salida 0 en ambas. Se usaron Ruby 3.2.11, RubyGems 3.4.19, Bundler 4.0.10, Jekyll 4.4.1 y `BUNDLE_FROZEN=true`. Las 37 gemas cargadas coincidieron por nombre, versión y plataforma con `Gemfile.lock`.
- No se detectaron regresiones nuevas en los artefactos. Los ocho HTML coincidieron con la referencia. Las diferencias esperadas se limitaron al CSS del HUD, su mapa de fuentes y las marcas de tiempo de los metadatos generados. La portada, el CSS y el SVG devolvieron HTTP 200 en ambas salidas. `AGENTS.md` quedó excluido y devolvió HTTP 404.
- `git diff --check 8091003` terminó con código 0. La advertencia LF/CRLF de `_includes/contact-links.html` y los avisos preexistentes de Sass `@import` fueron no bloqueantes. Los cambios de contacto se conservaron y quedaron fuera de las compilaciones de validación.

7.3 Incidencias pendientes

| Identificador | Observación | Prioridad | Fase |
| --- | --- | --- | --- |
| HUD-001 | Nombre pequeño a 320 px. | Media | 05 |
| HUD-002 | Compatibilidad con cqi, media queries y display: contents. | Media | 05 |
| HUD-003 | Zoom real y aumento de fuentes pendientes de validar. | Alta | 05 |
| NAV-001 | Contraste insuficiente de navegación. | Alta | 05 |
| NAV-002 | Menú móvil transparente superpuesto al HUD. | Alta | 05 |
| NAV-003 | Botón de navegación sin nombre accesible ni aria-controls. | Alta | 05 |
| PRJ-001 | Desbordamiento horizontal de Projects Grid a 320 px. | Alta | 05 |
| HERO-001 | Contraste insuficiente de la descripción del Hero. | Media | 04.2 |
| SCSS-001 | Deprecación de Sass @import. | Baja | Mantenimiento |
| TEST-001 | Advertencias del navegador no reproducidas por Codex. | Baja | 08 |
| BUILD-001 | Referencia absoluta al CSS en portfolio/index.html. HTTP 404 en Docker. | Media | 08 |

**Evidencia de PRJ-001:** El Grid de proyectos
disponía de 240 px, pero generaba columnas de
320 px. El documento presentaba un desbordamiento
horizontal de 40 px.

La modificación temporal de grid-template-columns
a minmax(0, 1fr) eliminó el desbordamiento y
restauró la escala del viewport a 1.

La modificación temporal fue eliminada.
La corrección permanente queda pendiente
para la Fase 05.

7.4 Limitaciones de la validación

- La configuración de producción de GitHub Pages
  fue reproducida localmente.
- La ejecución remota de GitHub Actions y el
  despliegue permanecen sin verificar.
- Las pruebas entre motores de navegador, zoom
  real y accesibilidad integral están pendientes.
- No se detectaron nuevas regresiones dentro
  del alcance evaluado.
- Los cambios locales de los archivos de contacto
  quedan excluidos de este checkpoint.

7.5 Checkpoint 01

**Estado: implementación técnicamente validada,
documentada y publicada.**

- Rama: feature/hud-integration.
- Checkpoint: 18e57a6.
- Commit: Phase 04.1: Implement responsive HUD grid and dynamic typography.
- Push confirmado en origin/feature/hud-integration.
- Rama master sin modificaciones derivadas de esta implementación.
- Merge y despliegue no realizados.

Veredicto: PASS WITH OBSERVATIONS.

8. Fase 04 — Implementación 02: Composición del Hero

**Estado: implementación completada y validada técnicamente.
Veredicto: PASS WITH OBSERVATIONS.**

- Rama: feature/hud-integration.
- Checkpoint de referencia: 18e57a6.
- Archivo de implementación: _sass/hero.scss.
- Arquitectura seleccionada: Arquitectura C.

8.1 Arquitectura y composición

- La descripción y el contenedor CTA comparten una
  columna centrada con un ancho máximo de 65ch.
- Ambos utilizan la misma familia tipográfica Barlow
  y el mismo tamaño de referencia adaptable.
- La descripción y los botones se alinean a la
  izquierda dentro de la columna central.
- Se conserva la arquitectura interna del HUD,
  su identidad y la proporción original 16:5 del SVG.

Propiedades personalizadas:

- --hero-content-width: 65ch.
- --hero-content-font-size:
  clamp(1rem, 0.9rem + 0.25vw, 1.125rem).
- --hero-content-spacing:
  clamp(1rem, 2vw, 2rem).
- --hero-cta-spacing:
  clamp(1.5rem, 2.5vw, 2.5rem).

La descripción utiliza el color existente $text
(#c8d6e5) y una altura de línea de 1.8.

El contenedor CTA conserva Flexbox, flex-wrap y una
separación de 1rem. Los botones mantienen sus estilos,
dimensiones y destinos originales.

No se introdujeron contenedores HTML, breakpoints,
dependencias ni modificaciones al SVG.

Los cambios locales de los archivos de contacto
permanecen fuera del alcance de esta implementación.

8.2 Registro actualizado de incidencias

Este registro actualiza el estado de las incidencias
documentadas en la sección 7.3.

| ID | Observación | Prioridad | Fase | Estado |
| --- | --- | --- | --- | --- |
| HUD-001 | Nombre pequeño en móvil. | Media | 05 | Pendiente |
| HUD-002 | Compatibilidad con cqi, media queries y display: contents. | Media | 05 | Pendiente |
| HUD-003 | Zoom real y aumento de fuentes. | Alta | 05 | Pendiente |
| NAV-001 | Contraste insuficiente de navegación. | Alta | 05 | Pendiente |
| NAV-002 | Menú móvil transparente superpuesto al HUD. | Alta | 05 | Pendiente |
| NAV-003 | Botón de navegación sin nombre accesible ni aria-controls. | Alta | 05 | Pendiente |
| PRJ-001 | Desbordamiento horizontal de Projects Grid. | Alta | 05 | Pendiente |
| HERO-001 | Contraste de la descripción del Hero. | Media | 04.2 | Resuelto en alcance evaluado |
| CTA-001 | Indicador de foco poco visible en el botón primario. | Alta | 05 | Pendiente |
| SCSS-001 | Deprecación de Sass @import. | Baja | Mantenimiento | Pendiente |
| TEST-001 | Advertencias del navegador de origen no confirmado. | Baja | 08 | Pendiente |
| BUILD-001 | Referencia absoluta al CSS del catálogo. | Media | 08 | Pendiente |

Resolución de HERO-001:

- Contraste original sobre fondo base: 3.86:1.
- Contraste actual verificado manualmente: 13.27:1.
- Umbral mínimo para texto normal: 4.5:1.
- Estimación de Codex sobre el fondo renderizado:
  entre 11.79:1 y 12.49:1.
- Estimación conservadora de las capas: 10.69:1.

La resolución se limita a las condiciones evaluadas.
No constituye una certificación integral de accesibilidad.

Registro de CTA-001:

- Componente: .hero-btn-primary.
- Codex identificó un indicador de foco poco visible.
- La causa probable es el recorte mediante clip-path.
- La incidencia también existe en el checkpoint 18e57a6.
- Las pruebas manuales confirmaron que ambos botones
  reciben el foco, pero la evaluación mediante teclado
  quedó inconclusa.
- La corrección queda reservada para la Fase 05.

Observación adicional de diseño:

- La separación entre el navbar y el contenedor HUD
  alcanzó 252.97 px en 768 × 1024.
- La inspección visual confirmó un espacio vertical
  considerable en tableta.
- No se clasifica como defecto ni regresión confirmada.
- Evaluar durante la revisión responsive de la Fase 05.

8.3 Evidencia de validación manual

Las pruebas manuales confirmaron la alineación
de la descripción y los CTA.

| Propiedad | 320 px | 390 px | 1440 px |
| --- | --- | --- | --- |
| Ancho de columna | 272 px | 342 px | 661.05 px |
| Margen izquierdo | 24 px | 24 px | 389.47 px |
| Tamaño de descripción | 16 px | 16 px | 18 px |
| Altura de botones | 44.80 px | 44.80 px | 44.80 px |
| Separación de botones | 16 px | 16 px | 16 px |
| Distribución | Vertical | Horizontal | Horizontal |

- La transición entre 991 y 992 px conserva
  la proporción 16:5 del SVG y la alineación
  de la descripción con los CTA.
- Se realizaron inspecciones visuales en
  320, 390, 768 y 1440 px.
- Ambos enlaces navegan correctamente hacia
  #projects y #contact mediante clic.
- Los encabezados de destino permanecen
  visibles debajo del navbar fijo.
- No se observaron nuevas regresiones
  dentro del alcance evaluado.

8.4 Auditoría independiente de Codex

Veredicto: PASS WITH OBSERVATIONS.

- Validación geométrica en 320, 390, 768,
  991, 992, 1012, 1440 y 1920 px.
- Desviación máxima del centrado: 0.01 px.
- Proporción original del SVG conservada.
- Estilos individuales de los botones intactos.
- Navegación mediante clic y Enter validada
  por Codex.
- Identificación de CTA-001 como incidencia
  preexistente.
- Las diferencias geométricas respecto a las
  pruebas manuales se explican por una barra
  vertical de 15 px en el entorno de auditoría.

Los resultados principales fueron contrastados
mediante pruebas manuales adicionales.

8.5 Validación formal de compilaciones

La validación se realizó desde PowerShell y Docker
utilizando copias aisladas del checkpoint 18e57a6
y de la implementación actual de hero.scss.

Se utilizó BUNDLE_FROZEN=true en las cuatro
compilaciones.

| Compilación | Tiempo de generación | Código de salida |
| --- | --- | --- |
| Desarrollo baseline | 0.089 s | 0 |
| Desarrollo current | 0.092 s | 0 |
| Producción baseline | 0.090 s | 0 |
| Producción current | 0.098 s | 0 |

Configuraciones:

- Desarrollo: JEKYLL_ENV=docker,
  _config.yml y _config_docker.yml.
- Producción: JEKYLL_ENV=production,
  _config.yml y baseurl /PortfolioGame.

Resultados:

- Las cuatro compilaciones finalizaron correctamente.
- Cinco advertencias visibles de Sass @import
  y diez repetitivas omitidas en cada compilación.
- No se observaron nuevas advertencias.
- Los archivos HTML y SVG permanecen idénticos
  respecto a la referencia.
- Las diferencias del CSS corresponden únicamente
  a la Arquitectura C.
- El CSS de desarrollo y producción coincide
  byte por byte para cada versión.
- feed.xml y sitemap.xml coinciden después de
  normalizar sus fechas de actualización.
- Los cambios locales de contacto quedaron
  excluidos de las compilaciones aisladas.

Validación HTTP:

| Recurso | Desarrollo | Producción local |
| --- | --- | --- |
| Página principal | 200 | 200 |
| main.css | 200 | 200 |
| GamePortfolio.svg | 200 | 200 |
| AGENTS.md | 404 | 404 |

BUILD-001 continúa presente en la referencia
absoluta al CSS del catálogo de proyectos.

8.6 Limitaciones de la validación

- La prueba manual de activación mediante
  teclado quedó inconclusa.
- El contraste sobre el fondo renderizado
  reportado por Codex es una estimación.
- Las advertencias de consola observadas
  manualmente tienen un origen no confirmado.
- PRJ-001 provoca un desbordamiento horizontal
  de 40 px a 320 px y reduce la escala del
  viewport aproximadamente a 0.88889.
- Las pruebas en dispositivos físicos, otros
  motores de navegador, zoom real y aumento
  de fuentes permanecen pendientes.
- GitHub Actions y el despliegue remoto no
  fueron ejecutados ni validados.
- La limpieza de los directorios temporales
  de compilación permanece pendiente.

8.7 Checkpoint 02

**Estado: implementación técnicamente validada
y documentada. Pendiente de commit y push.**

Veredicto: PASS WITH OBSERVATIONS.

La Fase 05 requiere autorización específica.