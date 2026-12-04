# CareLend Partner HR Portal

Clickable demo of the CareLend partner portal for HR teams at partner companies, built from the "CareLend Partner Portal (HR)" Claude Design canvas.

- `index.html` — the same small renderer as the MVP site, which runs the canvas screens as a plain website
- `screens.json` — every screen of the canvas
- `assets/` — logo, the employee upload Excel template, and the sample National ID image
- `vercel.json` — sends every page address to `index.html`

No build step. Vercel serves the folder as static files. `/signin` opens sign-in, `/demo` opens the Demo guide.

## Deploying

This folder is deployed by its own Vercel project, `carelend-partner-hr-portal`, from the `main` branch of this repo.
That project's **Root Directory must be `partner-hr`** (Vercel → Project Settings → Build and Deployment).
Without it, Vercel deploys the repo root, which is the MVP admin site, to the partner portal address.
