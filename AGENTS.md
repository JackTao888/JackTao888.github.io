# AGENTS.md

## Cursor Cloud specific instructions

This is a **static portfolio website** (HTML/CSS/vanilla JS) with zero build dependencies. There is no `package.json`, no bundler, no backend, and no database.

### Running the dev server

Serve the site locally with any static file server from the repository root:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/` in a browser.

### Linting

- **HTML**: `npx htmlhint index.html`
- **CSS**: `npx csslint css/style.css` (expect warnings about `gap` property and multiple heading/font-size declarations — these are false positives for modern CSS)

### Key files

| File | Purpose |
|------|---------|
| `index.html` | Main (and only) page — contains all HTML + inline JS |
| `css/style.css` | All styling |
| `*.jpg`, `*.webp` | Image assets (backgrounds, profile photo, icons) |

### Notes

- No automated test suite exists. Manual browser testing is the verification method.
- The site relies on Google Fonts CDN (`Space Grotesk`); it gracefully degrades to system fonts when offline.
- All JavaScript is inline in `index.html` (canvas animations, parallax, scroll effects, CV renderer).
- `index copy.html` is a backup/copy of the main file and is not served.
