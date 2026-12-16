# Anjir Ahmed Chowdhury — academic website

Static site (plain HTML + CSS, no build step). Works on GitHub Pages as-is.

| Page | File |
|---|---|
| About (home) | `index.html` |
| Research — the seven core papers | `research.html` |
| Publications — full list | `publications.html` |
| Experience | `Experience.html` |
| CV (web version + PDF link) | `cv.html` |

- Styles: `style.css` (homepage rules are scoped to `body.home`; inner pages to `body.rp`).
- Illustrations: `Resources/illus/*.svg` (homepage themes) and `Resources/research/*.svg` (one figure per paper). All are hand-written SVG and can be edited in any text editor.
- Icons: Font Awesome 6, self-hosted in `vendor/fontawesome` (no CDN needed).
- CV PDF: replace `Files/AAC_CV.pdf` to update the download on the CV page and homepage.

## Deploy on GitHub Pages
1. Push these files to the root of your repository.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)`.
