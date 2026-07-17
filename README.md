
# Navanip Priya B — Personal portfolio

This repository hosts a single-file static portfolio site:

- `index.html` — self-contained HTML/CSS/JS (no build step).
- `Navanip_Priya_B.pdf` — resume (must remain at repo root; linked from the site).

Deployment
- GitHub Actions workflow (.github/workflows/deploy.yml) runs on every push to `main`.
- The workflow uploads the repository root as a Pages artifact and then deploys with `actions/deploy-pages`.
- An empty `.nojekyll` file is present so GitHub Pages serves files as-is (no Jekyll processing).

Notes
- No bundler or npm required.
- Keep `Navanip_Priya_B.pdf` at the repository root so the "Download Resume" button works.
