# KlickSpark Themes

Static site for the KlickSpark Themes shop and studio: [https://theme.klicksparkmedia.com](https://theme.klicksparkmedia.com).

KlickSpark builds and sells original Shopify themes. This repository is that theme shop. It is not the separate agency and services site at [klicksparkmedia.com](https://klicksparkmedia.com).

## Local preview

No build step. Serve the folder and open the home page:

```bash
python3 -m http.server 8765
```

Then visit `http://127.0.0.1:8765/`.

## Deploy

Vercel deploys this site from `main`. A root `404.html` is used automatically for missing pages.
