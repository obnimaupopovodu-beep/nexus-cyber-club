# NEXUS — Cyber & PC Club Website

A modern, single-file static landing page for the **NEXUS** cyber and PC club.

## Live Preview

Open `index.html` directly in any modern browser — no build tools, no server required.

## Features

- **Dark / light mode** with toggle and system preference detection
- **Animated terminal** hero widget showing mock shell activity
- **Ticker banner** with scrolling event types
- **Animated stat counters** (IntersectionObserver + eased animation)
- **Scroll-driven reveal animations** (CSS `animation-timeline`)
- **Activity cards** with coloured accent borders per track
- **Events list** with date, meta, and status badges
- **Hardware lab** grid
- **Members leaderboard** with rank colours
- **CTA section** with gradient glow border
- **Fully responsive** — mobile-first layout, hamburger menu
- **Accessible** — semantic HTML, ARIA labels, skip link, focus rings, `prefers-reduced-motion` support

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | None — pure HTML/CSS/JS |
| Fonts | [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) + [Space Mono](https://fonts.google.com/specimen/Space+Mono) |
| Icons | [Lucide](https://lucide.dev) (CDN) |
| Animations | CSS scroll-driven animations + JS IntersectionObserver |
| Colors | OKLCH-based custom palette |

## Customisation

- Edit `--color-primary` to change the accent colour
- Replace stat `data-target` values with real numbers
- Update events in the `#events` section
- Swap leaderboard entries in `#members`
- Change the `mailto:` link in the CTA to your real contact address

## Deployment

Drop `index.html` into any static host:

```bash
# GitHub Pages — push to main, enable Pages in Settings
# Netlify — drag and drop the file
# Cloudflare Pages — connect repo, output dir: /
```

## License

MIT — use, adapt, and ship freely.
