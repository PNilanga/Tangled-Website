# Tangled — hand-crocheted, made with love

Landing page for Tangled. Self-contained HTML — no build step, no dependencies beyond Google Fonts (loaded via CDN).

## Files

- `index.html` — the landing page (this is what GitHub Pages serves)
- `Tangled Landing.html` — working copy (identical to index.html)
- `Tangled Landing Wireframes.html` — wireframes
- `Tangled Landing-print.html` — print-optimized version
- `assets/` — product photography (not currently referenced by the landing page)

## Hosting on GitHub Pages

1. Create a new repo on GitHub and push this folder to it:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
   git push -u origin main
   ```

2. On GitHub, go to **Settings → Pages**.
3. Under **Source**, pick **Deploy from a branch**.
4. Choose branch **main** and folder **/ (root)**. Save.
5. Wait ~1 minute. Your site will be live at:
   `https://YOUR-USERNAME.github.io/YOUR-REPO/`

### Custom domain (optional)
In **Settings → Pages → Custom domain**, enter your domain and follow the DNS instructions. Add a `CNAME` file at the repo root containing just the domain name.
