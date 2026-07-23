# Aventra Site — Deployment Guide

Static site for App Store Connect's required URLs (Privacy Policy, Support, Marketing). No build step — plain HTML/CSS, no external network calls.

## Contents

| File | Purpose |
|---|---|
| `index.html` | Landing page (Marketing URL) |
| `privacy.html` | Privacy Policy (Privacy Policy URL) |
| `terms.html` | Terms of Service (linked from the App Store subscription disclosure) |
| `support.html` | Support page + FAQ (Support URL) |
| `styles.css` | Shared stylesheet |
| `icon.png` | App icon (used as logo + favicon) |

## Before deploying — placeholders to fill

1. **Support email** — `helpsupport.aventra@gmail.com` on `support.html` is a **placeholder pending CEO confirmation** (see the HTML comment on that page). Note the internal Data Retention policy uses `helpsupport.aventra@gmail.com`; pick one and use it everywhere.
2. **Bracketed legal placeholders** on `privacy.html` and `terms.html`: `[EFFECTIVE_DATE]`, `[LAST_UPDATED_DATE]`, `helpsupport.aventra@gmail.com`, `[COMPANY_LEGAL_NAME]`, `[MAILING_ADDRESS]`, `[CLOUD_BACKEND_PROVIDER]`, `[RETENTION_WINDOW]`, `[MONTHLY_PLAN]`, `[ANNUAL_PLAN]`, `[TRIAL_LENGTH]`, `[USD_25_OR_50]`, `[GOVERNING_LAW_STATE]`, and the dispute-resolution choice in Terms §14.
3. **Attorney review** — both legal pages carry a "Draft — pending legal review" footer flag. Per the source drafts, do not submit to App Store Connect until counsel approves; remove the flags after approval.

---

## Option 1 — GitHub Pages

1. Create a new public repo on GitHub (e.g. `aventra-site`) under your account.
2. Upload the contents of this folder to the repo root. Either drag-and-drop the files in the GitHub web UI ("Add file → Upload files"), or from a terminal:
   ```bash
   cd "/Users/brandonbruce/Downloads/Finance APP/aventra-site"
   git init
   git add .
   git commit -m "Aventra site"
   git branch -M main
   git remote add origin https://github.com/<YOUR_GH_USERNAME>/aventra-site.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages → Build and deployment** → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → Save.
4. Wait ~1–2 minutes. The site is live at:
   `https://<YOUR_GH_USERNAME>.github.io/aventra-site/`
5. (Optional) Add a custom domain (e.g. `aventra.app`) under Settings → Pages → Custom domain, and create the CNAME/A records at your DNS provider. HTTPS is automatic.

**Resulting URLs for App Store Connect:**

| App Store Connect field | URL |
|---|---|
| Privacy Policy URL | `https://<YOUR_GH_USERNAME>.github.io/aventra-site/privacy.html` |
| Support URL | `https://<YOUR_GH_USERNAME>.github.io/aventra-site/support.html` |
| Marketing URL (optional) | `https://<YOUR_GH_USERNAME>.github.io/aventra-site/` |

Terms of Service URL (for the subscription disclosure in the app description and the in-app paywall): `https://<YOUR_GH_USERNAME>.github.io/aventra-site/terms.html`

---

## Option 2 — Netlify Drop (fastest, no account CLI needed)

1. Open `https://app.netlify.com/drop` in a browser (sign in / create a free Netlify account when prompted).
2. Drag the entire `aventra-site` folder from Finder onto the drop zone.
3. Netlify publishes instantly at a random URL like `https://random-name-123.netlify.app`.
4. Rename it: **Site settings → Site details → Change site name** → e.g. `aventra` → site becomes `https://aventra.netlify.app`.
5. (Optional) Add a custom domain under **Domain management**. HTTPS is automatic.
6. To update later: drag the folder onto the site's **Deploys** tab.

**Resulting URLs for App Store Connect:**

| App Store Connect field | URL |
|---|---|
| Privacy Policy URL | `https://<SITE_NAME>.netlify.app/privacy.html` |
| Support URL | `https://<SITE_NAME>.netlify.app/support.html` |
| Marketing URL (optional) | `https://<SITE_NAME>.netlify.app/` |

Terms of Service URL: `https://<SITE_NAME>.netlify.app/terms.html`

---

## Where these go in App Store Connect

- **App Information → Privacy Policy URL** — required (the app has accounts and IAP).
- **App Information (version page) → Support URL** — required.
- **Marketing URL** — optional, use the landing page.
- **App description** — the required auto-renewing-subscription disclosure block must include the Terms URL and Privacy URL (see `App Store Listing.md` §3).

## Verify after deploy

Open each URL on a phone: pages must load with no console errors and no external requests (the site makes none — system fonts only, all assets local).
