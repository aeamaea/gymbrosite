# GymBro — Marketing & Compliance Site

Static, dependency-free (pure HTML/CSS, no JS) site for GymBro. Serves two jobs:

1. **Apple review requirements** — a reachable **Privacy Policy URL** and **Support URL**.
2. **Landing page** — wordmark, features, and (once live) the App Store download badge.

This is a **standalone repo**, fully decoupled from the `gymlog` app repo
(which lives at `~/devel/z.ai/gymlog` and stays local/private). Everything here
uses **relative paths only**, so it works served from the repo subpath
`https://aeamaea.github.io/gymbrosite/`.

## Files

| File           | Purpose                                            |
| -------------- | -------------------------------------------------- |
| `index.html`   | Landing page (features, App Store badge)           |
| `privacy.html` | Privacy Policy — required by App Store Connect     |
| `support.html` | Support page + FAQ — required by App Store Connect |
| `assets/style.css` | Shared stylesheet (design tokens, components)   |
| `favicon.svg`  | Barbell mark, self-contained                       |

## Publish — ALREADY DONE (do not re-run)

Published Sep 15, 2026: public repo **`aeamaea/gymbrosite`**, GitHub Pages
deploying from branch `main` at repo root. The commands below are the record
of how — running them again would fail or clobber the live repo.

```bash
# (historical) from this repo root
git init -b main
git add .
git commit -m "Publish GymBro site"
gh repo create gymbrosite --public --source . --push
gh api repos/aeamaea/gymbrosite/pages -X POST -f 'source[branch]=main' -f 'source[path]=/'
```

Live URLs:

| Page          | URL                                                   |
| -------------- | ---------------------------------------------------- |
| Home          | `https://aeamaea.github.io/gymbrosite/`                |
| Privacy Policy| `https://aeamaea.github.io/gymbrosite/privacy.html`    |
| Support       | `https://aeamaea.github.io/gymbrosite/support.html`    |

(Extension-less forms `…/gymbrosite/privacy` and `…/gymbrosite/support` also
work — use whichever form you paste into App Store Connect.)

## URLs to paste into App Store Connect

In ASC, pick your app → left sidebar:

- **App Privacy → Privacy Policy URL** → `https://aeamaea.github.io/gymbrosite/privacy.html`
  (the privacy label itself stays **Data Not Collected**)
- **App Information → Support URL** → `https://aeamaea.github.io/gymbrosite/support.html`
- **App Information → Marketing URL** (optional) → `https://aeamaea.github.io/gymbrosite/`

## Editing this site later

One repo, one commit. From this folder:

```bash
git commit -am "<what changed>"
git push
```

Pages redeploys automatically on push (usually under a minute). Nothing needs
syncing anywhere else — the app repo has no copy of these files.

## After the listing goes live

`index.html` contains a loud `TODO(LAUNCH / APPLE REVIEW)` comment on the App
Store badge. Replace its `href="#"` with the real App Store URL from App Store
Connect, then:

```bash
git commit -am "Point App Store badge at live listing"
git push
```

## Local preview

No build step. Open `index.html` in a browser, or:

```bash
python3 -m http.server 8000   # from this repo root
# → http://localhost:8000/
```
