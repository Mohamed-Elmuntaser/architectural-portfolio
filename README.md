# MOHAMED ELMUNTASER — Architecture · Design · Art

Bilingual, responsive static portfolio prepared for GitHub Pages.

## Structure
- `index.html`, `styles.css`, `app.js`: website shell and behaviour.
- `assets/brand-mark.png`: preserved brand mark.
- `assets/site-visuals/`: website-only visual assets, separate from portfolio work.
- `projects/index.json`: ordered project archive.
- `projects/<project-id>/project.json`: bilingual project information and bilingual captions for every gallery image.
- `projects/<project-id>/images/`: only images belonging to that project.

## Project archive
The archive contains 46 records: 42 numbered design projects, two execution projects, one renovation project and one as-built survey, with 239 original project images. Project image assignment was rebuilt from the numbered divider slides in the original PowerPoint, including embedded shape-fill images. The project folder names, source slide ranges and gallery images follow those numbered boundaries.

Each gallery image has an English and Arabic caption. Project descriptions are bilingual and retain only project facts supported by the supplied presentation and the user's previously confirmed corrections.

The Arabic design-philosophy quote and its English translation are included in the Studio section. The certificates section remains a placeholder until the actual certificate files are supplied.

## Preview
Serve this folder with a static HTTP server; the project archive uses `fetch`, so opening `index.html` directly as a `file://` URL may block data loading.

## Publish
Upload the **contents** of this folder to the root of the GitHub Pages repository. The site is static and requires no backend or paid hosting.
