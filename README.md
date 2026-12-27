# WarmyTales website (GitHub Pages)

Public static site for **warmytales.com** — landing page plus the
Privacy Policy, Terms of Use, and Support pages the app and App
Store listing link to:

- https://warmytales.com/ (`index.html`)
- https://warmytales.com/privacy.html
- https://warmytales.com/terms.html
- https://warmytales.com/support.html

This is a **separate public repo** from the private app repo
(`Warmly`) — it contains only these public web pages, no app code
or secrets. Keep it that way.

## 1. Create the public repo and push

1. GitHub → New repository → name: `warmytales-site`,
   visibility: **Public**, no README/gitignore/license (this
   folder already has the files).
2. From this folder:

   ```bash
   cd warmytales-site
   git init
   git add .
   git commit -m "WarmyTales site"
   git branch -M main
   git remote add origin https://github.com/anupkumarsharma/warmytales-site.git
   git push -u origin main
   ```

## 2. Turn on GitHub Pages

Repo → **Settings → Pages**:

- **Build and deployment → Source:** Deploy from a branch
- **Branch:** `main`, folder: `/ (root)` → Save
- **Custom domain:** `warmytales.com` → Save
  (the `CNAME` file in this repo already contains
  `warmytales.com`, so Pages should pick it up automatically)

## 3. DNS at your registrar

Add these records for `warmytales.com`:

| Type  | Host | Value |
|-------|------|-------|
| A     | `@`  | `185.199.108.153` |
| A     | `@`  | `185.199.109.153` |
| A     | `@`  | `185.199.110.153` |
| A     | `@`  | `185.199.111.153` |
| CNAME | `www` | `anupkumarsharma.github.io` |

Remove any existing A/CNAME records for `@`/`www` that point
elsewhere (e.g. registrar parking pages). DNS can take a few
minutes to a few hours to propagate.

## 4. Enforce HTTPS

Back in **Settings → Pages**, once the DNS check passes and the
certificate is issued, tick **Enforce HTTPS**. (The checkbox may
be greyed out until the certificate is ready — check back in an
hour.)

## 5. Verify

- https://warmytales.com loads the landing page
- https://warmytales.com/privacy.html, `/terms.html`,
  `/support.html` all load over HTTPS
- www.warmytales.com redirects to warmytales.com
- Use these exact URLs in App Store Connect (Privacy Policy URL,
  Support URL) — they match `Config` in the app.

## Updating pages

Edit the HTML, commit, push to `main`. Pages redeploys in about
a minute. If the Terms change materially, also bump
`Config.termsVersion` in the app so parents re-agree (clickwrap).

## Notes / to confirm

- Support email shown: `support@warmytales.com` — set up that
  mailbox/forwarding at your registrar or email provider so mail
  actually arrives.
- Developer name: Anup Kumar. Date: December 26, 2026.
- Governing law in Terms: State of Oregon, USA — confirm this is
  what you want before submitting to the App Store.
