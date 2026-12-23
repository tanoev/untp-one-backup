# untp.one Website Backup

Backup of all files from [untp.one](https://untp.one) — downloaded 2026-12-23 via HTTP.

## Structure

```
index.html              — Landing page (~23KB)
assets/                 — Landing page images (5 files)
  beverage-card-D9Ir1-Fv.png
  explore-card-B-_bYxRP.jpg
  hero-phone-DC1v0qLP.png
  logo-DqAPVXO8.png
  nudge-card-ww991TMs.jpg
app/                    — Web app pages (16 HTML files, inline CSS/JS)
  index.html            — App entry point (Barú venue)
  app.html              — Main app page
  s2.html, s2-2.html, s2-3.html
  s3.html, s3-2.html, s3-4.html
  s4.html
  s5.html, s5-2.html, s5-4.html
  s6.html, s6-3.html
  s7.html, s7-2.html
```

## Details

- **Total files:** 22
- **Server:** 132.148.181.165 (GoDaddy shared hosting)
- **Tech:** Static HTML with inline CSS, Google Fonts (Plus Jakarta Sans)
- **App pages:** Multi-step onboarding/browsing flow for Barú venue
- All CSS is inline (embedded in `<style>` tags) — no external stylesheets
- All inter-page links are relative within `/app/`
