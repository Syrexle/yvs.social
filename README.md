# yvs.social

Landing page for **YV$**, a social and networking project (coming soon).

Plain static HTML/CSS, no build step. Pushing to `main` deploys to GitHub Pages via `.github/workflows/pages.yml`.

- `index.html`: the page
- `assets/`: stylesheet, optimised logo (WebP), favicon and og:image
- `CNAME`: custom domain `yvs.social`
- `DNS.md`: Namecheap DNS setup

Preview locally:

```bash
python3 -m http.server 8765
```
