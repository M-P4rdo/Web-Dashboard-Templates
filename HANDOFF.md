# HANDOFF: guía para quien produzca las plantillas

Documento para la instancia de Claude (o persona) que desarrollará las plantillas de este repo. El esqueleto ya existe; las plantillas aún no.

## 1. Objetivo

Una galería de plantillas de dashboards web (HTML, CSS y JavaScript, sin build obligatorio) que se puedan abrir con un servidor estático, adaptar y reutilizar. Una plantilla por área: Finance, HR, CRM, Real Estate, E-Commerce, Education, Marketing, Management y otras (operaciones, logística, ventas...). Cada plantilla debe verse cuidada, ser responsive y funcionar con los datos de ejemplo.

## 2. Estructura

```
templates/<nombre>/   una carpeta por plantilla
shared/               design tokens, componentes de gráficos, datos de ejemplo
references/           REFERENCES.md
```

Cada `templates/<nombre>/` contiene como mínimo:

- `index.html`, `styles.css`, `app.js` (o módulos ES en `js/`).
- `README.md` bilingüe (español primero, luego `## 🇬🇧 English`): caso de uso, stack, cómo abrirla, cómo cambiar los datos.
- `preview.png` (captura 1600x900 aprox.).
- `data/` solo si necesita datos propios; lo común va en `shared/sample-data/`.

## 3. Convención de nombres

- Carpetas y archivos en minúsculas con guiones: `sales`, `real-estate`, `e-commerce`.
- Variables CSS con prefijo de token: `--color-*`, `--space-*`, `--font-*`, `--radius-*`.
- Sin dependencias globales ocultas: las librerías (por ejemplo una de gráficos) se cargan con versión fija y se anotan en el README de la plantilla. Preferir librerías con licencia permisiva.
- Accesibilidad: contraste suficiente, modo claro y oscuro, no depender solo del color.

## 4. Datos ficticios

Todo dato es ficticio y de un **retail/distribución genérico**: sin nombres de empresas reales, sin sector específico, sin datos personales. Fuente: la base `retail` de `Synthetic-Data-Hub` (sucursales, productos, ventas diarias, inventario, presupuesto, encuestas).

Para obtenerlos, desde una copia de `Synthetic-Data-Hub`:

```
python -m generators sync retail <carpeta-temporal-fuera-del-repo>
```

`sync` copia `databases/retail/` a `<proyecto>/db/retail/`: DDL y CSV completos (incluido `fact_sales` comprimido), demasiado grande para este repo y fuera de la estructura definida. Por eso ejecútalo hacia una carpeta temporal fuera del repo (o, si lo ejecutas dentro, borra `db/` después) y copia a `shared/sample-data/` solo CSV pequeños o agregados. Alternativamente, exporta a CSV las tablas necesarias (`fact_sales` agregada por mes/sucursal/línea, `dim_branch`, `dim_product_line`, `dim_calendar`...) a `shared/sample-data/` o a `templates/<nombre>/data/`. Mantén los archivos pequeños (agrega o recorta fechas); los dashboards web no deben cargar millones de filas. Las áreas que no encajan con retail (HR, Education, Real Estate...) usan datos inventados igualmente genéricos, generados con un script reproducible (semilla fija) que se guarda junto a los datos.

## 5. Referencias e inspiración

- Bandeja de inspiración (local, no se publica): `_dashboard-inspiration/`, en la carpeta raíz de repos junto a `_publisher/`. Contiene un `README.md` de uso, `links.md` con URLs y el material suelto (capturas, PDFs, videos) que el dueño del repo va dejando. Léelo entero antes de empezar y pide aclaraciones si falta contexto.
- Las referencias **inspiran, no se copian**: no reproduzcas un diseño píxel a píxel, no copies código, logos, textos ni ilustraciones de terceros. Combina ideas (jerarquía, disposición, tipos de gráfico) en un diseño propio.
- Cada fuente que haya influido se **acredita** en `references/REFERENCES.md` (plantilla, fuente, autor, enlace, qué inspiró, licencia). No copies a este repo los enlaces de la bandeja salvo los que sean referencias genéricas que quieras acreditar.
- No incluyas capturas ni material de la bandeja dentro del repo; las `preview.png` son capturas de **tus** plantillas.

## 6. Cómo encolar commits (publicación programada)

Los commits no se hacen push directamente. Se preparan y se publican con el calendario del publicador (`_publisher/`):

1. Trabaja y haz commits en `_publisher/staging/Web-Dashboard-Templates` (Conventional Commits, agrupados por cambio lógico, p. ej. un commit por plantilla; nunca vacíos ni de relleno). Parte de la rama `main`; el primer commit local "base" representa el commit de licencia de GitHub y no se exporta.
2. Antes de exportar, si el repo ya existe en GitHub, trae sus cambios (`git pull --ff-only`).
3. Exporta cada commit con `git format-patch --binary` (las capturas `.png` son binarios).
4. Guarda los parches en carpetas por fecha: `_publisher/queue/<AAAA-MM-DD>/Web-Dashboard-Templates-NN.patch` (NN = 01, 02...).
5. Añade una entrada por parche a `_publisher/calendar.json` (`date`, `repo`, `patch`, `message`), **al final, sin reordenar** las existentes.
6. Máximo **4 commits por día** en total entre todos los repos; reparte en fechas libres.
7. Antes de dar por listo, pasa las comprobaciones: términos prohibidos (`_publisher/forbidden-terms.txt`, subcadena sin distinguir mayúsculas), marcas reales (lista de `Synthetic-Data-Hub/tests/data/real_brands.txt`, palabra completa) y secretos (`gitleaks`; sin contraseñas en URLs ni YAML).
8. El dueño del repo **aprueba cada cola** antes de programarla. `publish-today.ps1` aplica los parches del día con la fecha real y hace push; si no existe el repo en GitHub, se crea vacío y público el día de su primer commit.

## 7. Qué NO hacer

- No añadir `LICENSE` (ya lo crea GitHub, MIT).
- No usar nombres de empresas, sistemas internos ni sectores concretos.
- No incluir claves, tokens, URLs internas, correos ni datos reales.
- No reescribir commits ya encolados.

## 🇬🇧 English

Guide for the Claude instance (or person) who will build the templates in this repo. The skeleton exists; the templates do not yet.

### 1. Goal

A gallery of web dashboard templates (HTML, CSS and JavaScript, no mandatory build step) that open from a static server and can be adapted and reused. One template per area: Finance, HR, CRM, Real Estate, E-Commerce, Education, Marketing, Management and others (operations, logistics, sales...). Each should look polished, be responsive and work with the sample data.

### 2. Structure

```
templates/<name>/   one folder per template
shared/             design tokens, chart components, sample data
references/         REFERENCES.md
```

Each `templates/<name>/` contains at least `index.html`, `styles.css`, `app.js` (or ES modules in `js/`), a bilingual `README.md` (Spanish first, then `## 🇬🇧 English`: use case, stack, how to open it, how to change the data), `preview.png` (about 1600x900) and a `data/` folder only if it needs its own data; common data goes in `shared/sample-data/`.

### 3. Naming convention

- Lowercase, hyphenated folders and files: `sales`, `real-estate`, `e-commerce`.
- CSS variables with token prefixes: `--color-*`, `--space-*`, `--font-*`, `--radius-*`.
- No hidden global dependencies: load libraries with a pinned version and note them in the template README. Prefer permissively licensed libraries.
- Accessibility: enough contrast, light and dark modes, never rely on color alone.

### 4. Fictional data

All data is fictional, from a **generic retail/distribution business**: no real company names, no specific sector, no personal data. Source: the `retail` database of `Synthetic-Data-Hub` (branches, products, daily sales, inventory, budget, surveys).

From a copy of `Synthetic-Data-Hub`:

```
python -m generators sync retail <scratch-folder-outside-the-repo>
```

`sync` copies `databases/retail/` into `<project>/db/retail/`: DDL plus the full CSVs (including a gzipped `fact_sales`), which is too big for this repo and outside the defined structure. So run it into a scratch folder outside the repo (or, if you run it inside, delete `db/` afterwards) and copy only small or aggregated CSVs into `shared/sample-data/`. Alternatively, export the needed tables to CSV (`fact_sales` aggregated by month/branch/product line, `dim_branch`, `dim_product_line`, `dim_calendar`...) into `shared/sample-data/` or `templates/<name>/data/`. Keep files small (aggregate or trim dates). Areas that do not fit retail (HR, Education, Real Estate...) use equally generic invented data produced by a reproducible script (fixed seed) stored next to the data.

### 5. References and inspiration

- Inspiration inbox (local, never published): `_dashboard-inspiration/`, in the repos root folder next to `_publisher/`. It has a usage `README.md`, `links.md` with URLs and the loose material (screenshots, PDFs, videos) the owner drops in. Read it fully before starting and ask if context is missing.
- References **inspire, they are not copied**: do not reproduce a design pixel by pixel, and do not copy third-party code, logos, text or illustrations. Combine ideas (hierarchy, layout, chart types) into your own design.
- Every source that influenced a template is **credited** in `references/REFERENCES.md` (template, source, author, link, what it inspired, license). Do not copy the inbox links into this repo unless they are generic references you want to credit.
- Do not put inbox screenshots or material in the repo; `preview.png` files are screenshots of **your** templates.

### 6. How to queue commits (scheduled publishing)

Commits are never pushed directly. They are prepared and published through the publisher calendar (`_publisher/`):

1. Work and commit in `_publisher/staging/Web-Dashboard-Templates` (Conventional Commits, grouped by logical change, e.g. one commit per template; never empty or filler commits). Start from `main`; the first local "base" commit stands in for GitHub's license commit and is not exported.
2. Before exporting, if the repo already exists on GitHub, pull its changes (`git pull --ff-only`).
3. Export each commit with `git format-patch --binary` (`.png` screenshots are binary).
4. Store patches in dated folders: `_publisher/queue/<YYYY-MM-DD>/Web-Dashboard-Templates-NN.patch` (NN = 01, 02...).
5. Append one entry per patch to `_publisher/calendar.json` (`date`, `repo`, `patch`, `message`), **at the end, without reordering** existing ones.
6. At most **4 commits per day** across all repos; spread them over free dates.
7. Before calling it ready, run the checks: forbidden terms (`_publisher/forbidden-terms.txt`, case-insensitive substring), real brands (`Synthetic-Data-Hub/tests/data/real_brands.txt`, whole word) and secrets (`gitleaks`; no passwords in URLs or YAML).
8. The repo owner **approves each queue** before it is scheduled. `publish-today.ps1` applies the day's patches with the real date and pushes; if the GitHub repo does not exist yet, it is created empty and public on the day of its first commit.

### 7. Do not

- Add a `LICENSE` (GitHub creates it, MIT).
- Use company names, internal systems or specific sectors.
- Include keys, tokens, internal URLs, emails or real data.
- Rewrite already queued commits.
