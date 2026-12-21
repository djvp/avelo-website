# Avelo website

Static one-page website for **Avelo Pty Ltd** (ABN 20 692 987 385), an NDIS provider in South Australia.

No build step. Everything is plain HTML, CSS and JavaScript:

```
index.html          the whole site
assets/             photos and favicon
```

## Preview locally

Open `index.html` in a browser, or run:

```
python3 -m http.server 8000
```

then visit http://localhost:8000.

## Before going live

- [ ] Replace `[Your area]` in `index.html` (3 places) with the town or region
- [ ] Confirm `info@avelo.com.au` exists and is monitored
- [ ] Only keep the "Screened" wording once every worker's NDIS Worker Check is done
- [ ] Keep "NDIS provider" (not "registered") until NDIS Commission registration is approved

## Going live (pick one)

**Netlify (recommended, free):** New site from Git, pick this repo, no build command, publish directory `/`. Then add the custom domain `avelo.com.au` and follow the DNS steps Netlify shows.

**GitHub Pages:** Settings > Pages > Deploy from branch `main` / root. Add `avelo.com.au` as the custom domain and create the DNS records GitHub shows. (Pages on a private repo needs a paid GitHub plan.)

## How the interactive parts work

- **Is Avelo the right fit?** Chips match needs to services and build a `mailto:` enquiry.
- **FAQ** accordion and **enquiry form** also use `mailto:` links, so no server or form service is needed. To receive form submissions without email apps, swap in Netlify Forms or Formspree later.
- Scroll animations use CSS `animation-timeline` where supported and are switched off for visitors with "reduce motion" turned on.

## Photo credits

Photos from [Unsplash](https://unsplash.com) under the Unsplash License (free for commercial use, no attribution required). Swap in real team photos, with consent, when available.
