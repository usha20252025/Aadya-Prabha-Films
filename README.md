# Aadya Prabha Films — Website

A clean, static website. No build step, no dependencies to install — it just runs.

## What's inside

```
index.html          The whole site (one page, with #about, #vision, #projects, #contact sections)
css/style.css        All styling
js/script.js          Mobile menu behavior
assets/               Logo files (already sized for web)
favicon.ico            Browser tab icon
```

## Deploying to Cloudflare Pages (recommended — matches your domain)

1. Log into your Cloudflare dashboard.
2. Go to **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
3. Drag this entire folder in (or the unzipped contents of it).
4. Once deployed, go to your Pages project → **Custom domains** → add your domain from Cloudflare.
5. Done — Cloudflare handles HTTPS automatically.

No build command, no framework, no install step needed. It's a static site.

## Testing it locally first (optional)

If you want to preview it on your own computer before uploading:

- **Easiest:** just double-click `index.html` — it'll open in your browser directly.
- **More accurate (recommended):** if you have Python installed, open a terminal in this
  folder and run:
  ```
  python3 -m http.server 8000
  ```
  Then visit `http://localhost:8000` in your browser. This avoids a couple of minor
  browser quirks that can happen when opening the file directly.

## Editing content later

- **Text:** open `index.html` in any text editor — the words in the About, Vision,
  Projects, and Contact sections are plain, readable English right in the file.
- **Colors:** open `css/style.css` — the very top of the file has all the colors named
  clearly (`--gold`, `--black`, `--cream`, etc.) so you can adjust the whole palette from
  one place.
- **The project slate:** when you're ready to reveal more, edit the `<div class="slate-card">`
  block in `index.html` — genre and status only for now, by design.

## Notes

- The logo is used in three places: the small round mark in the header/footer, and the
- 
  full rectangular version in the hero. Both are already cropped and optimized — no need
  to touch them.
- No stock photography or third-party images are used anywhere, by design.
- Fully responsive — tested down to mobile phone width.
