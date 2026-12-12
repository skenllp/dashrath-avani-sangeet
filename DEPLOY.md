# Dashrath & Avani — Sangeet Night invitation

Static site (plain HTML/CSS/JS, no build step). Ready for Vercel.

## Deploy on Vercel
1. Push this folder to a Git repo (or run `vercel` inside it with the Vercel CLI).
2. Framework preset: **Other**. Build command: *(none)*. Output directory: *(leave empty / root)*.
3. After you know the final URL, replace `https://dashrath-avani-sangeet.vercel.app` in `index.html`
   (canonical, `og:url`, `og:image`, `twitter:image`) with your real domain — search for `dashrath-avani-sangeet.vercel.app`.
   WhatsApp/Facebook previews need absolute URLs, so this matters.

## Things still to fill in
| What | Where |
|---|---|
| RSVP Google Apps Script URL | `RSVP_ENDPOINT` in `index.html` — see `GOOGLE_SHEET_SETUP.md` |
| RSVP notification email | `NOTIFY_EMAIL` in `google-apps-script/Code.gs` |
| Sangeet Google Maps link | `EVENT_CONFIG.sangeet.mapsUrl` in `index.html` (date/time already set: 17 Jan 2027, 5–10 PM) |

## Files
- `intro.mp4` — opening video (same as `sangeet.mp4`) (plays once per browser session; skip button appears after 2 s)
- `sangeet.mp4` — Sangeet Night card video
- `music.webm` — background music (carried over from the reference site — replace with music you have rights to use)
- `hero-bg.jpg`, `couple-bg.jpg`, `footer-bg.jpg`, `gallery/` — couple photographs
- `og-image.jpg` — 1200 × 630 link-preview image
- `favicon.svg` — D & A monogram
