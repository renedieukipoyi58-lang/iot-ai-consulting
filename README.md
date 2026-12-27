# IoT AI Consulting

Official website for IoT AI Consulting.

## Website
- Entry point: `index.html`
- Hosting: GitHub Pages
- Default branch: `main`

## Publish
This repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`.
In GitHub, open **Settings → Pages**, set **Build and deployment → Source** to **GitHub Actions**, and save. The workflow will then publish the site on pushes to `main`.

## Forms
The current HTML contains Netlify form attributes. GitHub Pages is static hosting and does not process form submissions or CV uploads. Before collecting real customer or contractor information, connect both forms to a form provider or secure backend, test file upload limits, and configure notification and retention policies.

## Custom domain
Add the registered domain under **Settings → Pages → Custom domain** only after purchasing it and configuring its DNS records. Do not add a CNAME for a domain that has not been registered.
