# SuperHyre — landing page

A static, responsive landing page built from the `superhyre` Figma design (orange variant).
No build step, no dependencies. Just HTML + CSS, fonts loaded from Google Fonts.

## Files

```
superhyre/
├── index.html      # the whole page
├── .nojekyll       # tells GitHub Pages to serve files as-is
├── README.md
└── assets/         # drop the 4 design images here (see below)
```

## Images

The page ships complete — `assets/` already contains engraving-style artwork generated
to match the design's monochrome aesthetic, so nothing is missing or broken.

If you'd rather use the **exact artwork from the Figma file**, export these frames as PNG
and overwrite the files in `assets/` with these names (the page picks them up automatically):

| File name                | Figma element                          |
|--------------------------|----------------------------------------|
| `assets/hero-hands.png`  | the engraving hands behind the wordmark |
| `assets/card-matching.png` | "Matching that doesn't guess" image   |
| `assets/card-vetting.png`  | "Vetting that goes past the resume" image |
| `assets/card-speed.png`    | "Speed that doesn't cut corners" image |
| `assets/card-people.png`   | "The people are already here" image    |

To export from Figma: select the image layer → right panel → Export → PNG → Export.
Once a file is present, it replaces the placeholder texture automatically.

## Deploy to GitHub Pages

### Option A — quickest (web UI)
1. Create a new repository on GitHub (e.g. `superhyre`).
2. Upload the contents of this folder (`index.html`, `.nojekyll`, `assets/`) to the repo
   root — drag-and-drop works via **Add file → Upload files**.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source: Deploy from a branch**, branch **main**,
   folder **/ (root)**. Save.
5. Wait ~1 minute. Your site is live at `https://<your-username>.github.io/superhyre/`.

### Option B — command line
Run these from inside this `superhyre/` folder (replace `<your-username>`):

```bash
git init
git add .
git commit -m "SuperHyre landing page"
git branch -M main
git remote add origin https://github.com/<your-username>/superhyre.git
git push -u origin main
```

Then enable Pages as in Option A, steps 3–5.

> Pushing to GitHub requires your own login, so that final `git push` has to be run by you.
> Everything up to it is ready to go.
