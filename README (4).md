# Mechanical & CAD Standards Portal

A static, single-page reference library of mechanical/CAD drafting standards
(ASME, ISO, ASTM, AWS) plus the Knorr-Bremse vehicle braking ISO standards set.
No backend, no build step — just one HTML file.

## Deploy to GitHub + Render

1. **Create a GitHub repo** and push this folder:
   ```bash
   git init
   git add .
   git commit -m "Standards portal"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```

2. **On Render.com:**
   - Click **New +** → **Static Site**
   - Connect your GitHub repo
   - Build command: *(leave blank)*
   - Publish directory: `.` (the repo root, since `index.html` is here)
   - Click **Create Static Site**

Render will build nothing (there's nothing to build) and serve `index.html`
directly. You'll get a live URL like `https://your-site.onrender.com`.

## Editing the data

All standards live in the `STANDARDS` array near the top of the `<script>`
block in `index.html`. Each entry is a plain JS object:

```js
{code:"ISO 1101", title:"...", org:"ISO", category:"...", status:"active",
 scope:"...", isoLink:"https://...", pdfNote:"..." /* optional */}
```

Add, edit, or remove entries there — everything else (search, filters, stats)
updates automatically.
