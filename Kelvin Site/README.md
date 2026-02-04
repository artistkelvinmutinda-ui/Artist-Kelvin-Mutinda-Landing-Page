# Kelvin Mutinda — Artist site

Static portfolio site for Kelvin Mutinda (Kenya → Reno): acrylic, sculpture, murals, custom paint, clothing, footwear, furniture, music, tattoo.

## Editing

- **Contact links**: In `index.html`, search for `YOUR_GMAIL@gmail.com` and `YOUR_HANDLE` and replace with Kelvin’s real Gmail and Instagram handle.
- **Substack / YouTube**: When he creates those, update the `href` and remove the “(coming soon)” text for those links.

## OneDrive

The site uses **relative paths** (e.g. `assets/01_portfolio_images/hero_03.jpg`). It will work:

- When you open `index.html` in a browser from the Kelvin Site folder (double‑click or “Open with” browser).
- When you deploy the **same folder** to Netlify (see below).

OneDrive sync can sometimes lock files while saving. If you see “file in use,” wait a few seconds and save again, or copy the folder to a non‑synced location (e.g. Desktop without OneDrive) to edit, then copy back. Deploying to Netlify does **not** require OneDrive; you deploy a copy of the files.

## Deploying to Netlify (no terminal)

1. **Option A — Drag and drop**  
   Go to [app.netlify.com](https://app.netlify.com) → “Add new site” → “Deploy manually.” Drag the **entire “Kelvin Site” folder** (with `index.html`, `styles.css`, `script.js`, `netlify.toml`, and the `assets` folder inside it) into the drop zone. Netlify will build and give you a URL.

2. **Option B — GitHub**  
   Put this folder in a GitHub repo (e.g. create a repo, upload these files via the GitHub website). In Netlify: “Add new site” → “Import an existing project” → GitHub → choose the repo. Set **Publish directory** to the folder that contains `index.html` (e.g. root `/` if the repo root is Kelvin Site). Deploy.

After deploy, all image paths will work because they’re relative to the site root.

## Folder structure

```
Kelvin Site/
  index.html      ← main page
  styles.css      ← layout and design
  script.js       ← nav, lightbox, footer year
  netlify.toml    ← Netlify config (publish = ".")
  README.md       ← this file
  assets/
    01_portfolio_images/
    02_process/
    03_murals/
    04_commissions/
```

## Substack & YouTube

- **Substack**: Create at [substack.com](https://substack.com). Add the profile or newsletter URL to the Contact section in `index.html`.
- **YouTube**: Create channel, then add the channel URL to the Contact section in `index.html`.

No terminal is required to run or deploy this site.
