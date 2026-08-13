# Aventra Site — Deployment Guide

Static site for App Store Connect's required URLs (Privacy Policy, Support, Marketing) plus
launch-day SEO/social assets. No build step — plain HTML/CSS, no external network calls, no
frameworks, no CDNs. Deploys as-is to Vercel, GitHub Pages, or Netlify.

## Contents

| File | Purpose |
|---|---|
| `index.html` | Landing page (Marketing URL) |
| `support.html` | Support page + FAQ (Support URL) |
| `privacy.html` | Privacy Policy (Privacy Policy URL) |
| `terms.html` | Terms of Service (linked from the App Store subscription disclosure) |
| `404.html` | Custom not-found page |
| `styles.css` | Shared stylesheet |
| `icon.png`, `apple-touch-icon.png`, `favicon.ico`, `favicon-32.png` | App icon assets (DR-014 dragon/spark-coin icon) |
| `og-image.png` | 1200×630 social share image (Open Graph / Twitter card) |
| `images/` | Landing-page screenshot placeholders + a README on swapping in real App Store screenshots |
| `robots.txt` | Allows all crawlers, points to `sitemap.xml` |
| `sitemap.xml` | Lists the 4 real pages (index, support, privacy, terms) |

## Before deploying — placeholders to fill

1. **Domain.** Every canonical/OG/Twitter/sitemap URL in this pack points at the placeholder
   domain `https://aventra.app/`. If that domain isn't secured and attached yet, either:
   - find-and-replace `https://aventra.app` with your actual deployed URL (e.g.
     `https://aventra.vercel.app`) across `index.html`, `support.html`, `privacy.html`,
     `terms.html`, `404.html`, `robots.txt`, and `sitemap.xml`, **or**
   - deploy first, attach the domain later (see "Custom domain" below), and do the
     find-and-replace once `aventra.app` is live.
2. **App Store link placeholder.** `index.html`'s two CTA buttons point to
   `https://apps.apple.com/app/id6791837469` — a placeholder App ID. Confirm this is the
   real App Store Connect app ID before or shortly after submission; update both
   `href="https://apps.apple.com/app/id...`  occurrences if it changes.
3. **Bracketed legal placeholders** on `privacy.html` and `terms.html` (content unchanged
   from the existing draft, still pending counsel): `[EFFECTIVE_DATE]`, `[LAST_UPDATED_DATE]`,
   `[COMPANY_LEGAL_NAME]`, `[MAILING_ADDRESS]`, `[CLOUD_BACKEND_PROVIDER]`,
   `[RETENTION_WINDOW]`, `[MONTHLY_PLAN]`, `[ANNUAL_PLAN]`, `[TRIAL_LENGTH]`,
   `[USD_25_OR_50]`, `[GOVERNING_LAW_STATE]`, and the dispute-resolution choice in Terms §14.
4. **Attorney review** — both legal pages carry a "Draft — pending legal review" footer flag.
   Per the source drafts, do not submit to App Store Connect until counsel approves; remove
   the flags after approval.
5. **Real screenshots** — `images/` ships with generated placeholders so the landing page
   isn't broken. See `images/README.md` for how to swap in real App Store screenshots.

---

## Option 1 — Vercel (CLI)

1. Install the CLI once: `npm i -g vercel`
2. From this folder, deploy:
   ```bash
   cd "/Users/brandonbruce/Downloads/Finance APP/aventra-site"
   vercel login
   vercel --prod
   ```
3. When prompted: link to a new project (e.g. `aventra-site`), accept the defaults — no
   build command, no output directory override needed (Vercel serves static files as-is).
4. Vercel prints the production URL, e.g. `https://aventra-site.vercel.app`.
5. Vercel auto-serves `404.html` for unmatched routes and `robots.txt`/`sitemap.xml` at
   their root paths with no extra config needed for a plain static deploy.

**Resulting URLs for App Store Connect:**

| App Store Connect field | URL |
|---|---|
| Privacy Policy URL | `https://<PROJECT>.vercel.app/privacy.html` |
| Support URL | `https://<PROJECT>.vercel.app/support.html` |
| Marketing URL (optional) | `https://<PROJECT>.vercel.app/` |

Terms of Service URL: `https://<PROJECT>.vercel.app/terms.html`

---

## Option 2 — GitHub Pages

1. Create a new public repo on GitHub (e.g. `aventra-site`) under your account, or reuse the
   existing `aventra-site` repo already configured (`origin` remote is
   `https://github.com/a1goldenspark-boop/aventra-site.git`).
2. Push the contents of this folder to the repo root:
   ```bash
   cd "/Users/brandonbruce/Downloads/Finance APP/aventra-site"
   git add .
   git commit -m "Launch website pack"
   git push origin master
   ```
3. In the repo: **Settings → Pages → Build and deployment** → Source: **Deploy from a
   branch** → Branch: `master` (or `main`), folder `/ (root)` → Save.
4. Wait ~1–2 minutes. The site is live at:
   `https://<YOUR_GH_USERNAME>.github.io/aventra-site/`
5. GitHub Pages serves `404.html` automatically for unmatched paths on a project site.

**Resulting URLs for App Store Connect:**

| App Store Connect field | URL |
|---|---|
| Privacy Policy URL | `https://<YOUR_GH_USERNAME>.github.io/aventra-site/privacy.html` |
| Support URL | `https://<YOUR_GH_USERNAME>.github.io/aventra-site/support.html` |
| Marketing URL (optional) | `https://<YOUR_GH_USERNAME>.github.io/aventra-site/` |

Terms of Service URL: `https://<YOUR_GH_USERNAME>.github.io/aventra-site/terms.html`

---

## Option 3 — Netlify Drop (fastest, no CLI needed)

1. Open `https://app.netlify.com/drop` in a browser (sign in / create a free Netlify account
   when prompted).
2. Drag the entire `aventra-site` folder from Finder onto the drop zone.
3. Netlify publishes instantly at a random URL like `https://random-name-123.netlify.app`.
4. Rename it: **Site settings → Site details → Change site name** → e.g. `aventra` → site
   becomes `https://aventra.netlify.app`.
5. Netlify auto-serves `404.html` for unmatched routes on a plain static deploy.
6. To update later: drag the folder onto the site's **Deploys** tab.

**Resulting URLs for App Store Connect:**

| App Store Connect field | URL |
|---|---|
| Privacy Policy URL | `https://<SITE_NAME>.netlify.app/privacy.html` |
| Support URL | `https://<SITE_NAME>.netlify.app/support.html` |
| Marketing URL (optional) | `https://<SITE_NAME>.netlify.app/` |

Terms of Service URL: `https://<SITE_NAME>.netlify.app/terms.html`

---

## Attaching the aventra.app custom domain later

Once `aventra.app` is purchased/owned and you've picked a host above:

- **Vercel:** Project → **Settings → Domains** → add `aventra.app` (and `www.aventra.app` if
  desired) → Vercel shows the exact A/CNAME records to add at your DNS provider → HTTPS is
  issued automatically once DNS resolves.
- **GitHub Pages:** Repo → **Settings → Pages → Custom domain** → enter `aventra.app` → add
  the four GitHub Pages A records (`185.199.108.153`, `.109.153`, `.110.153`, `.111.153`) at
  your DNS provider, or a `CNAME` record for a `www` subdomain → check "Enforce HTTPS" once
  it's available.
- **Netlify:** Site → **Domain management → Add a domain** → `aventra.app` → either delegate
  DNS to Netlify (simplest) or add the A/CNAME records Netlify shows you at your existing DNS
  provider → HTTPS is automatic via Let's Encrypt.

After the domain is attached and resolving, do the find-and-replace described in step 1 of
"Before deploying" above so canonical/OG/sitemap URLs point at `https://aventra.app/` instead
of the temporary host URL — then redeploy.

---

## After deploying — set these in the Aventra app

Once the site has a stable URL (temporary host URL or the `aventra.app` custom domain), set
these two environment variables for the Expo app so the in-app legal links point at the live
pages instead of any placeholder:

```
EXPO_PUBLIC_TOS_URL=https://aventra.app/terms.html
EXPO_PUBLIC_PRIVACY_URL=https://aventra.app/privacy.html
```

(Swap in the temporary host URL, e.g. `https://aventra-site.vercel.app/terms.html`, if the
custom domain isn't attached yet.)

## Where these go in App Store Connect

- **App Information → Privacy Policy URL** — required (the app has accounts and IAP). Use
  the deployed `privacy.html` URL.
- **App Information (version page) → Support URL** — required. Use the deployed
  `support.html` URL.
- **Marketing URL** — optional. Use the deployed landing page (`index.html` / root).
- **App description** — the required auto-renewing-subscription disclosure block must
  include the Terms URL and Privacy URL.

## Verify after deploy

- Open each URL (`/`, `/support.html`, `/privacy.html`, `/terms.html`, and a broken link to
  confirm `404.html` renders) on a phone: pages must load with no console errors and no
  external requests — the site makes none (system fonts only, all assets local).
- Confirm `/robots.txt` and `/sitemap.xml` are reachable at the domain root.
- Spot-check the social preview (paste the URL into a link-preview tool or a private
  Slack/iMessage draft) to confirm `og-image.png` renders correctly.
