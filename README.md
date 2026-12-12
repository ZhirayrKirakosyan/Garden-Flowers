# Garden Flowers · կայք / сайт / website

Static site (no build step): `index.html` + `assets/` + `vercel.json`.

## Deploy on Vercel

### Option 1 — GitHub (recommended)
1. Create a new GitHub repository and upload everything from this folder (Add file -> Upload files).
2. On vercel.com: Add New -> Project -> Import the repository.
3. Framework Preset: **Other**. Build Command and Output Directory: leave empty. Click **Deploy**.
4. Custom domain: Project -> Settings -> Domains.

### Option 2 — Vercel CLI
```
npm i -g vercel
cd garden-flowers-vercel
vercel        # preview
vercel --prod # production
```

## Notes
- Orders open Instagram DM (@garden_flowers_vanadzor) with a short copied text; call buttons use +374 93 639 462.
- Fonts load from Google Fonts (needs internet).
- To edit text: translations are in the `T` object inside the `<script>` of index.html (hy / ru / en).
