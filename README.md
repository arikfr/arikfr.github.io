# arikfr.com

Plain static HTML/CSS, no build step. Hosted on GitHub Pages (custom domain via `CNAME`).

- `/` — personal homepage (`index.html`)
- `/running-widgets/` — app page; `privacy.html` and `support.html` are served at
  `/running-widgets/privacy` and `/running-widgets/support` (GitHub Pages resolves extensionless URLs).
- Screenshots: replace files in `running-widgets/images/` keeping the same names, or edit the
  `<section class="shots">` list in `running-widgets/index.html`.
- App Store link: replace the `cta soon` span in `running-widgets/index.html` (see comment).

Preview locally: `python3 serve.py 8000` → http://127.0.0.1:8000
