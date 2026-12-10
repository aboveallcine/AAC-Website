# Above All Media — aboveallmediasc.com

Cinematic video & drone marketing site for Above All Media, Hilton Head Island SC.

## Deploy

Static site — works on GitHub Pages, Netlify, Cloudflare Pages, or any static host.

**GitHub Pages (quickest):**
1. Create a new GitHub repo (e.g. `AAC-Website`)
2. Push this folder to it
3. Settings → Pages → Source: Deploy from branch → `main` / `/ (root)`
4. Add custom domain: `aboveallmediasc.com`
5. At your domain registrar, add a CNAME record pointing `aboveallmediasc.com` → `<username>.github.io`

## Missing Assets

These images were in the original repo but are not on this machine. The site will still load — missing portfolio images gracefully hide via `onerror`. Replace the placeholders when you find originals:

| File | Used for | Status |
|------|----------|--------|
| `IMG_4680.jpg` | Real Estate portfolio card | **MISSING** — need 1280×720 property/rental photo |
| `IMG_4528.jpg` | Hospitality portfolio card | **MISSING** — need 1280×720 restaurant/resort photo |
| `liveevents.png` | Drone/Aerial portfolio card | **MISSING** — need 1280×720 drone/event image |
| `socialmediamanagement.png` | Social/Ads portfolio card | **MISSING** — need 1280×720 social media image |
| `crabweb.jpg` | Contact section background | **MISSING** — any HHI texture/landscape works |
| `assets/images/social-preview.jpg` | OG/Twitter share card | **MISSING** — need 1200×630 branded preview |

## Present Assets

- `index.html` — full v4 "Altitude" site (self-contained CSS/JS)
- `thank-you.html` — form submission confirmation
- `assets/video/hero.mp4` — desktop hero (6.8 MB)
- `assets/video/hero-mobile.mp4` — mobile hero (3.1 MB)
- `assets/video/hero-poster.jpg` / `hero-poster-mobile.jpg`
- `assets/video/flight-lighthouse.mp4` / `flight-sunrise.mp4` — drone loops
- `assets/vendor/lenis.min.js` — smooth scroll (MIT)
- `assets/images/logo/above-all-media-logo-lighthouse-CROPPED-tight-transparent.webp`
- `DJI_0648 2.jpg` — About section background
