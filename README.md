# Vero Beach

Vero Beach hub from Web3Vero. Tides, fishing, local AI concierge, and community projects in Indian River County, Florida.

Live repo: https://github.com/web3vero/verobeach

## What it is

A static hub page and project index. No framework, no JavaScript, no tracking, no build step. The page links out to the live projects instead of duplicating their data.

- VeroTides, https://verotides.com, Indian River Lagoon tides, solunar fishing windows, bridges, and lagoon conditions.
- Web3Vero, https://web3vero.com, AI concierge and custom technology for Vero Beach businesses.
- OmegaLabz, https://omegalabz.com, research peptides with third party COAs, research use only.
- Galaxy Class Entertainment, https://galaxyclassent.com, music and booking.
- Edgewood Art Village, https://edgewoodfilmfest.com, art village and film festival, in beta.

## Run it

No install. Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8137
```

Then open http://127.0.0.1:8137/index.html

## Files

- `index.html`, the hub page, single file, CSS in the head, images in `assets/`.
- `assets/hero.webp`, sunrise over the Atlantic at Jaycee Park, boardwalk through sea oats and sea grapes, used at the top of the page.
- `assets/logo.webp`, sun over a wave, used in the header and as favicon.
- `assets/lagoon-sunset.webp`, sunset over the Indian River Lagoon from Riverside Park, Barber Bridge, in the VeroTides card.
- `assets/round-island.webp`, Round Island Riverside Park boardwalk over the lagoon, used as the social share image.
- `PROJECTS.md`, project list with status and links.

## Architecture

One static page. Content is real links and real project status, no placeholder copy, no fake live data. Tide data lives on verotides.com, not in this repo. Graphics are local WebP files, no external fonts or scripts.

## Anti-vibe check

After every page change, run the tools in `docs/anti-vibe-check.md`: Impeccable source scan, slopscore, and vibecop. Fix what they flag, do not ship with known tells.

## Contact

Mike Foley, Web3Vero, mike@web3vero.com, https://web3vero.com
