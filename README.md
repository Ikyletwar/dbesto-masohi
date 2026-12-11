# d'BestO × d'SRUPUt — Masohi

The outlet site for d'BestO in Masohi, Central Maluku. One HTML file. No build step, no dependencies, no server.

`dbesto-SUPER-single.html` is a complete four-page site inlined into a single document: CSS, JavaScript, the logo as embedded SVG, and every food photo as base64. Navigation runs on hash routes (`#/index`, `#/menu`, `#/tentang`, `#/lokasi`), so back/forward, deep links and bookmarks work from `file://` without a backend.

![demo](assets/demo.gif)

## Pages

| Route | Content |
| --- | --- |
| `#/index` | Hero, favourite items, TikTok-voucher ordering, the three standards kept since 1994, reviews, location teaser |
| `#/menu` | Full price list — ayam ala carte (22), chicken box & shake (9), burger (12), cemilan (9), paket combo (18), minuman (12) |
| `#/tentang` | Three-decade history, timeline (1994 → today), non-negotiable principles, kitchen gallery |
| `#/lokasi` | Address, landmark, embedded map, services, payment, and the three ways to order |

## Run

Double-click `index.html`. That is the whole deployment story.

To host it, put the file on any static host:

```bash
# GitHub Pages
git clone https://github.com/Ikyletwar/dbesto-masohi.git
# Settings → Pages → Deploy from branch → main / (root) — this site lives at the repository root, the overview at `docs/`
```

It also runs untouched from Netlify, Cloudflare Pages, a USB stick, or a phone's local storage. There is nothing to install and nothing that phones home — the page makes no external requests except Google Fonts and the Google Maps embed.

## What is inside

- **Design system in `:root`.** Warm paper palette (`#fbf7f0`), crimson (`#cf2419`) and Malay-yellow accents, Fraunces for display and Inter for text, one `--ease` curve used everywhere.
- **Hash router.** A tiny `hashchange` listener swaps `.page` sections, sets `aria-current`, moves focus and scrolls to top; unknown routes fall back to the home page.
- **Menu filtering.** Sticky category chips (`Ayam`, `Chicken Box`, `Burger`, `Cemilan`, `Paket Combo`, `Minuman`) filter the price tables and sync to the URL.
- **Motion, used sparingly.** IntersectionObserver reveal on sections, a marquee strip under the hero, hover lift on cards — all disabled under `prefers-reduced-motion`.
- **Self-contained images.** ~8 MB total because every photo is a data URI. Copy the file, and the images come with it. No CDN, no hotlinking, nothing to break.

## File size, honestly

8 MB is the price of a single file with all photos embedded. If you would rather have a lean page, extract the data URIs to real files under `assets/` and point `<img src>` at them — the markup is otherwise unchanged, and the site drops to a few hundred KB.

## Notes

Menu prices follow d'BestO's published list and may vary slightly by outlet; the page says so and points customers at the cashier. Logo and food photography belong to d'BestO. Address and ordering flow reflect the Masohi outlet at Jl. Abdullah Solissa, Ampera, opposite Terminal Binaya.

## License

MIT for the page code. Brand assets remain the property of d'BestO.
