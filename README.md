# Vignesh S — portfolio

Static site (HTML + three.js from CDN). No build step.

## Deploy to GitHub Pages
1. Create a public repo named `Vignesh2122.github.io` on GitHub.
2. Push these files to the `main` branch:
   ```bash
   git init -b main
   git add .
   git commit -m "Portfolio site"
   git remote add origin https://github.com/Vignesh2122/Vignesh2122.github.io.git
   git push -u origin main
   ```
3. In the repo: Settings → Pages → Source: **GitHub Actions**.
4. The workflow in `.github/workflows/pages.yml` deploys on every push.
   Site URL: https://vignesh2122.github.io

## Preview locally
```bash
python3 -m http.server 8080   # open http://localhost:8080
```
