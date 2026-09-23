# Mascot State Machine

An interactive, static mascot animation and state-machine playground. The production entry point is `index.html`; `support.js` contains the exported Design Canvas runtime.

## Run locally

No install or build step is required. From the project directory, run:

```sh
python3 -m http.server 4173
```

Then open <http://localhost:4173>.

> The page loads pinned React 18.3.1 assets from unpkg and IBM Plex Mono from Google Fonts, so an internet connection is required on first load.

## Publish to GitHub

Create an empty GitHub repository, then run:

```sh
git remote add origin https://github.com/YOUR_ACCOUNT/YOUR_REPOSITORY.git
git push -u origin main
```

The local repository is already initialized on the `main` branch. Replace the example URL with the URL of your empty GitHub repository.

## Deploy with Vercel

1. In Vercel, choose **Add New → Project** and import the GitHub repository.
2. Leave **Framework Preset** as **Other**. No build command, output directory, or environment variables are needed.
3. Deploy. Future pushes to `main` will update production; pull requests and other branches receive preview deployments.
4. In **Project Settings → Domains**, add the intended subdomain (for example, `mascot.example.com`).
5. If the parent domain is not managed by Vercel DNS, add the exact DNS record Vercel displays at your DNS provider. Vercel provisions HTTPS after DNS verification.

## Project files

- `index.html` — production state-machine page
- `favicon.svg` — site icon
- `support.js` — browser runtime used by the export
- `Mascot Animation.dc.html` — earlier animation prototype
- `Mascot Animation v1 (tweens).dc.html` — tween-based prototype
- `vercel.json` — static hosting and security-header configuration
