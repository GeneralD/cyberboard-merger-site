# Cyberboard Merger — Landing Site

![Astro](https://img.shields.io/badge/Astro-6-BC52EE?logo=astro&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-38BDF8?logo=tailwindcss&logoColor=white) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white) ![status](https://img.shields.io/badge/status-live-22C55E)

![Cyberboard Merger — mix your RGB light show](assets/banner.png)

The marketing / landing page for **Cyberboard Merger** — a community-built, open-source
toolkit for merging and remixing **CYBERBOARD R4** LED animations. Cherry-pick custom
LED pages from any number of config files and fuse them into one, then flash it to your
board.

The product ships in two flavors, both featured on the site:

| Edition | Repo | Stack |
| --- | --- | --- |
| **GUI** — web + desktop, live previews | [GeneralD/miaomerge](https://github.com/GeneralD/miaomerge) · [live app](https://miaomerge.vercel.app) | React 19 + Tauri v2 |
| **CLI / TUI** — terminal-native, `uvx`-runnable | [GeneralD/angrymiao-cyberboard-config-merger](https://github.com/GeneralD/angrymiao-cyberboard-config-merger) | Python · rich · questionary |

## Design

A collectible **blister-pack** aesthetic for the gamer audience — full-spectrum RGB
neon (synthwave magenta · cyan · purple), CRT scanlines, holographic-foil accents,
crop marks, and layered shadows for depth. Built under the
[ui-ux-pro-max](https://www.npmjs.com/package/uipro-cli) design system (style:
*Vibrant & Block-based × Retro-Futurism*; type: Russo One + Chakra Petch).

## Tech stack

- **[Astro](https://astro.build)** — static output, zero client JS (except the
  code-block copy button)
- **[Tailwind CSS v4](https://tailwindcss.com)** — CSS-first theme tokens
- **[Cloudflare Workers](https://developers.cloudflare.com/workers/static-assets/)**
  static assets — global edge, Git-connected auto-deploy via Workers Builds

## Develop

```bash
bun install      # install deps
bun run dev      # local dev server (http://localhost:4321)
bun run build    # build static site to dist/
bun run preview  # serve the built dist/
```

## Deploy

Pushing to `main` triggers a **Cloudflare Workers Builds** redeploy (auto-detects
`bun.lock`, runs `bun run build`). For a manual deploy:

```bash
bun run build
wrangler deploy
```

---

Open source. Community project — **not affiliated with or endorsed by Angry Miao**.
CYBERBOARD is a trademark of its respective owner.
