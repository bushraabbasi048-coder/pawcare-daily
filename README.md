# PawCare Daily

Static HTML/CSS/JS site with two Vercel serverless functions (`/api/subscribe`, `/api/contact`).

## Deploy to Vercel
1. Go to vercel.com > Add New > Project, and drag-and-drop this folder (or push to GitHub and import it).
2. Framework Preset: **Other**. Build command: none. Output directory: leave empty (project root).
3. Click Deploy. You get a live `*.vercel.app` link.

Or with the CLI: `npm i -g vercel && vercel --prod`

## Optional: deliver form emails
Add these in Vercel > Settings > Environment Variables (uses Resend, resend.com):
`RESEND_API_KEY`, `MAIL_FROM` (verified sender), `MAIL_TO` (your inbox).
Without them the forms validate and show success but nothing is emailed.

## Edit content
Pages are generated from `build_src/build.py` and `build_src/content.py`:
`python3 build_src/build.py` regenerates all HTML, sitemap and search index.
Before launch, change `url` and `email` in `build_src/content.py` to your real domain/email, then rebuild.
