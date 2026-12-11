# Zestwell — Citrus Season

A browser-based, immersive citrus-season product/gallery concept. The current experience is delivered as a single HTML page with CSS and JavaScript, including a Three.js module import.

## Run locally

The page is static. Because it loads JavaScript modules and third-party resources, serve it over HTTP rather than opening it as a local file:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Technical notes

- The page imports Three.js from jsDelivr using an import map.
- Typography is loaded from Google Fonts.
- A network connection is required for these external resources.
- This is a visual concept, not a live shop or fulfilment service. Do not treat displayed products or prices as real offers unless separately verified.

## Deployment

Deploy the repository root as a static site. Keep the relative paths and module imports intact, and test the experience on desktop and mobile browsers after deployment.
