# CampSite — release demo site

QR code landing pages for the CIS 454 release demo poster, Dec 5 2026.
Served by GitHub Pages from the root of this repo.

## Pages

| Page | URL |
|---|---|
| Landing | `https://dtstaple.github.io/releasedemo/` |
| Diagrams | `https://dtstaple.github.io/releasedemo/diagrams.html` |
| SDLC story | `https://dtstaple.github.io/releasedemo/sdlc.html` |

## Before the demo

1. **Replace `REPLACE_WITH_APP_URL`** with the deployed CampSite URL.
   It appears once each in `index.html`, `diagrams.html` and `sdlc.html`.

   ```
   grep -rl REPLACE_WITH_APP_URL . | xargs sed -i '' 's|REPLACE_WITH_APP_URL|https://your-app-url|g'
   ```

   (On Linux drop the `''` after `-i`.)

2. **Fill in `sdlc.html`.** Six stages are scaffolded with `[ Your words here ]`
   placeholders. Everything else on the site is written.

3. **Turn on GitHub Pages:** Settings → Pages → Source: *Deploy from a branch*
   → branch `main`, folder `/ (root)` → Save. Live in about a minute.

4. **Generate the QR codes** from the three URLs above once Pages is live.

## Layout

```
index.html      landing, links to both sides plus the live app
diagrams.html   use case, class, sequence, architecture
sdlc.html       six lifecycle stages
style.css       shared styling, mobile first
img/            14 diagrams and screenshots
```

Mobile first throughout — every one of these pages is opened by someone
scanning a QR code on a phone.
