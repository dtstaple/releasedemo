# CampSite — release demo site

QR code landing pages for the CIS 454 release demo poster, Dec 5 2026.
Served by GitHub Pages from the root of this repo. Live.

## Pages

| Page | URL | QR code |
|---|---|---|
| Landing | `https://dtstaple.github.io/releasedemo/` | yes |
| Diagrams | `https://dtstaple.github.io/releasedemo/diagrams.html` | yes |
| SDLC story | `https://dtstaple.github.io/releasedemo/sdlc.html` | yes |
| Demo launcher | `https://dtstaple.github.io/releasedemo/demo.html` | yes |

All four URLs are permanent. Print QR codes against these and nothing else.

## The one thing left to do

`demo.html` holds the only copy of the deployed app URL, on a single `href`
marked with a comment block. Replace `https://REPLACE-WITH-APP-URL` with the
real one.

```
grep -n "REPLACE-WITH-APP-URL" demo.html
```

The three other pages link to `demo.html`, not to the app, so this is the only
line to change. It can be changed at any time, including after the QR codes are
printed, without invalidating them.

## Layout

```
index.html      landing, links to both sides plus the demo
diagrams.html   before and after: analysis artefacts vs what shipped
sdlc.html       twelve sprints, velocity, six lifecycle stages, CI pipeline
demo.html       launcher for the live app, warns about free-tier cold start
style.css       shared styling, mobile first
.nojekyll       stop Pages running Jekyll over the tree
img/            poster diagrams and screenshots
img/before/     first-semester analysis diagrams
```

Mobile first throughout. Everyone arrives here by scanning a QR code on a phone.

## Deploying changes

Pages serves from `main` at the repo root. Push to `main` and it is live in
about a minute.

```
git add -A && git commit -m "..." && git push
curl -sI https://dtstaple.github.io/releasedemo/ | head -1   # want HTTP/2 200
```
