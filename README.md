# Studio MSwitsersphotography — 3D Studio Tour

An interactive 3D web model of **Daglichtstudio Solana** (**5 m × 11 m**, ~55 m², Werft 25, 2440 Geel, [mswitsersphotography.be](https://mswitsersphotography.be/daglichtstudiosolana)), built so Maura can show her photography studio to clients before they book. It runs directly from `index.html` with zero backend, deploys on GitHub Pages, and embeds cleanly inside her Showit website like a floating PNG cutout.

## How It Started & Purpose
The goal was simple: give visitors a realistic, interactive way to explore Maura's real daylight studio—checking the layout, furniture setups, one-way sheer curtains, and how natural sunlight enters the room throughout the year—right inside her website.

It started as a quick `3 m × 11 m` Stronghold-inspired roof-cutaway prototype, was corrected to the true `5 m × 11 m` footprint using real studio photos and a walkthrough video, and grew step by step into a detailed 3D tour with procedural textures, an astronomical clear-sky sun simulator calibrated to Geel (`51.1621° N, 4.9889° E`, `161.4°` SSE storefront), clickable one-way privacy sheers, and a Sims-style layout editor for planning future setups.

## From 3D Tour to a Mini-Game
Once the studio itself looked right, bringing it to life turned into its own creative adventure:
- **Avatars & Dogs:** Maura's avatar evolved through six 3D prototypes (Lego, Roblox, Funko, Nendoroid, and Hybrid A+B) into the final sculpted, IK-rigged character holding her Canon camera. Along the way came random visitors (with collision-free arm and kiss rigs) and **9 animated dog breeds** (3 coats each = 27 looks) that greet, sniff around, play zoomies and fetch, earn treats, and pose for photos.
- **Free View as Maura's Camera:** Walking inside the studio wasn't just a fly-around—it became standing in Maura's shoes with real 24–70 mm lenses, landscape/portrait framing, and a working shutter.
- **The Hidden Mini-Game (`src/game/`):** Seeing the avatars, animations, and first-person camera working together naturally sparked the idea of a hidden **"being Maura"** mini-game. Between exploring the studio, players can manage bookings across months, frame and score photos, clean up paw prints, and unlock new studio gear.

## Repositories (3-Repo Setup)
1. **Private source repo (`builds-Studio-MSwitsersphotography-3D`):** Single source of truth where David and Maura collaborate on the code (`main` branch).
2. **David's public showcase (`MSwitsersphotography-studio-3D`):** GitHub Pages deploy target (`deploy` and `main`) published with `pnpm publish:public`, showing the full showcase with owner tools & the hidden mini-game.
3. **Maura's public website repo (under Maura's account):** GitHub Pages deploy target for `pnpm build:maura` (`maura-site/`), containing only the clean visitor view embedded on her Showit site.

## Two Editions
Both editions are built from the same codebase via `src/edition.ts`:
- **Maura's Website (`pnpm build:maura` → `maura-site/`):** Clean visitor-only experience—look around the studio, switch approved scenes, walk through in Free View, and toggle "Photo demo" (Maura with visitors). The editor, Dogs mode, and mini-game are completely excluded from the compiled bundle.
- **David's Showcase (`pnpm build` → `assets/`):** Full interactive version with owner authoring tools (`Ctrl+E` / `Cmd+E` or triple-click the title), Scenes, custom Photo Places, Dogs mode, and the hidden mini-game.

## Built with AI — AGY & Claude
Directed, reviewed, and tested by David & Maura across roughly **26,000 lines of TypeScript/CSS** (109 files in `src/`):

- **AGY (Antigravity) — ~25–30%**
  - Project scaffolding & zero-server classic IIFE build pipeline (`file://` and GitHub Pages ready)
  - `5 m × 11 m` studio shell & smart back-face cutaway (walls, storefront, 4.15 m entrance vestibule, toilet door, lighting & invisible shadow envelope)
  - Astronomical clear-sky NOAA solar simulator for Werft 25, Geel
  - Initial Sims-style furniture editor & Layers / `+ Add` catalog foundation
  - Early Maura avatar prototypes (Lego, Roblox, Funko, Nendoroid, and Hybrid A+B)
  - One-way daytime privacy curtains (see-through from inside, opaque from outside)
  - Transparent PNG-style cutout canvas & faded front parking apron
  - Dockable side control rail & grouped Switches panel
  - WhatsApp / Open Graph preview image (`assets/preview.jpg`) & GitHub Pages setup
  - Local `evolution/` visual history gallery (gitignored)

- **Claude — ~70–75%**
  - Final sculpted, IK-rigged Maura avatar
  - Random visitors (with collision-free arm/kiss rigs) and all 9 animated vinyl-toy dog breeds
  - Cloth & photo-accurate furniture, rugs, fireplace, dining set, and prop models
  - Living photoshoot & playtime choreography (door hosting, sniffing, zoomies, fetch, treats, chores)
  - Saved scenes & portable studio `.json` import/export
  - Custom Photo Places & "Make your own" pose editor
  - Free View real-lens camera POV, phone layout & adaptive quality
  - Two-edition Pro build pipeline (`src/edition.ts`, `scripts/maura-page.mjs`)
  - The entire hidden "being Maura" mini-game (`src/game/`)

## Project Structure
- `index.html` — Entry page loading the compiled IIFE bundle (`assets/studio.js` & `assets/studio.css`) plus Open Graph / WhatsApp preview tags.
- `assets/` — Built production bundle for David's GitHub Pages showcase (`preview.jpg` copied from `public/`).
- `src/studio/` — 3D architecture, procedural textures, furniture, curtains, lighting, avatars, dogs, and animations.
- `src/components/` — HUD overlays, editor panels, camera viewfinder, phone touch guard, and sun clock.
- `src/game/` — Hidden "being Maura" mini-game (excluded from `build:maura`).
- `public/` — Static assets copied into `assets/` on build (`preview.jpg`).
- `maura-site/` — Local output of `pnpm build:maura` for Maura's separate repository (gitignored).
- `evolution/` — Local visual evolution gallery comparing prototypes and past builds (gitignored).
- `references/` — Local-only reference photos, screenshots, and notes (gitignored).
- `AGENTS.md` — Detailed architecture notes, domain rules, and handoff guide for AI agents.

## Commands
- `pnpm install` — Install dependencies.
- `pnpm build` — Type-check (`tsc -b`) and rebuild `assets/` for `index.html`.
- `pnpm build:maura` — Build the visitor-only edition into `maura-site/` (`MAURA_SITE_URL=https://…` enables link preview tags).
- `pnpm publish:public` — Build and publish only `index.html`, `README.md`, and `assets/` to the public showcase repo (`MSwitsersphotography-studio-3D`, both `deploy` and `main`). Supports `--dry-run` and `--no-build`.
- `pnpm use-studio <file>` — Publish an exported studio `.json` layout into `src/published/studio.json`.
