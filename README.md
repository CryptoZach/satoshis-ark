# SATOSHI'S ARK®

Static website for the **SATOSHI'S ARK®** platform — a Platform as a Service (PaaS)
for crypto-collectibles and application tokens.

**U.S. Trademark Reg. No. 6,053,907** (registered May 12, 2020).

## Purpose

This site serves as the substitute specimen for the USPTO Office Action issued
February 23, 2026 in connection with the 6-year Section 8 affidavit. It demonstrates
direct association between the SATOSHI'S ARK® mark and each of the three registered
Class 042 PaaS services.

See `USPTO_RESPONSE/` for the §2.20 declaration text and response checklist.

## Local preview

```bash
# from the repo root
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a GitHub repo (e.g. `satoshisark/satoshisark.github.io` for a user-site,
   or any repo and enable Pages from the Settings → Pages tab).
2. Push the repo:
   ```bash
   git remote add origin git@github.com:YOUR-USER/REPO.git
   git push -u origin main
   ```
3. In repo Settings → Pages, set Source to `main` branch, `/ (root)`.
4. Visit the published URL, then screenshot it (with the URL bar and timestamp
   visible) for the USPTO specimen.

## Files

- `index.html` — the site
- `styles.css` — styling
- `.nojekyll` — tells GitHub Pages to serve files as-is, no Jekyll processing
- `USPTO_RESPONSE/declaration.md` — §2.20 declaration text to sign
- `USPTO_RESPONSE/response-checklist.md` — submission checklist
