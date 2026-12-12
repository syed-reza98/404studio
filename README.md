# 404 Studio

Single-page landing site: one `index.html` with inline CSS and JavaScript. No build step, no dependencies (fonts load from Google Fonts).

- **Live:** https://404studio-opal.vercel.app
- **Host:** Vercel. Headers and clean URLs are set in `vercel.json`; `*.md` and `*.bak` files are not deployed.

## Preview locally

```bash
python3 -m http.server 8000
```

## Keep these current

- **Open slots and month:** the header pill and the closing call-to-action box.
- **Domain:** if it changes, update `canonical`, `og:*`, `twitter:image` and the JSON-LD block in `<head>`.
- **Contact address:** search `index.html` for `mailto:`, `BOOKING_EMAIL` (the fallback link) and the JSON-LD `email` field.
- **Booking form:** saves to [Pageclip](https://pageclip.co/docs); the site key is in the form’s `action`. In the Pageclip dashboard, keep the live domain on the site’s allowed domains and check which address gets the notification emails.
- **Share images:** `og-image.png` (1200×630) and `logo.png` (512×512).
