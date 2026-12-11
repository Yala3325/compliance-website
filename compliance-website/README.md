# Compliance for Research Analysts — Figma implementation

Static responsive HTML/CSS/JS implementation of the supplied two-section Figma landing page.

## Run locally

Open this folder in VS Code, then run:

```bash
python -m http.server 5500
```

Open http://localhost:5500

## Deploy to Vercel

1. Push this folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Framework preset: **Other**; Build command: leave blank; Output directory: `.`.
4. Deploy and test the resulting URL at 1440, 1280, 768 and 375px.

Note: the illustration crops are taken from the supplied Figma screenshots to preserve the visible reference artwork. Export the original illustration layers from Figma later for a cleaner production asset.
