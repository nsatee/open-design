---
name: relish-design-system
description: Agent-usable skill entry for the Relish design system. Future agents read this before generating Relish surfaces so the visual direction, type pairing, tokens, and component classes stay consistent across projects.
user-invocable: true
tags:
  - design-system
  - relish
  - influencer-marketing
  - tailwind
  - nextjs
  - react
source: wise-application
category: Custom
surface: web
---

# Relish Design System — Agent Skill

This skill gives a future Open Design agent everything it needs to render Relish surfaces correctly. Read it before touching any artifact in this project.

## What's inside

```
relish-design-system/
├── DESIGN.md                  ← canonical visual rules (read first)
├── colors_and_type.css        ← single source-of-truth tokens
├── README.md                  ← package guide, preview manifest, reuse workflow
├── SKILL.md                   ← this file
├── build/                     ← canonical Relish runtime assets (logo, brandmark, favicon)
├── assets/                    ← convenience aliases of build/
├── preview/                   ← 10 reviewable preview cards
│   ├── colors-primary.html
│   ├── colors-theme-light.html
│   ├── colors-theme-dark.html
│   ├── typography-specimens.html
│   ├── spacing-tokens.html
│   ├── spacing-radius.html
│   ├── spacing-shadows.html
│   ├── components-buttons.html
│   ├── components-inputs.html
│   └── brand-assets.html
├── ui_kits/app/               ← chat-style Relish app shell (runnable)
│   ├── index.html
│   ├── README.md
│   └── components/
│       ├── App.jsx
│       ├── Sidebar.jsx
│       ├── CampaignList.jsx
│       ├── ChatArea.jsx
│       ├── MessageBubble.jsx
│       └── InputBar.jsx
├── source_examples/           ← preserved source components (outside context/)
└── context/                   ← intake evidence (read-only)
```

## Source context

Built from the `wise-application/` Next.js 14 monorepo (source path: `/Users/nattawodsatee/Desktop/Project/wise-application/`). Monorepo layout: `apps/marketing` (public Relish marketing site), `apps/web` (creator + brand dashboard), `packages/ui` (shared component library), `packages/tailwind-config` (token + plugin source-of-truth).

Intake evidence:

- `context/local-code/wise-application.md` — 32 KB Markdown digest covering product narrative, file inventory, palette, typography, component shapes.
- `context/local-code/wise-application/files/` — file-by-file snapshots including:
  - `apps/web/src/app/globals.css` (full HSL color variable scale)
  - `packages/tailwind-config/color-theme.ts` (the new hex + Tailwind-object form semantic palette)
  - `packages/tailwind-config/index.ts` (six custom Tailwind plugins + screen + grid extensions)
  - `apps/marketing/src/app/page.tsx` and `apps/web/src/app/(app)/inbox/page.tsx` (canonical product surface patterns)
  - `apps/web/src/assets/relish-*.svg|*.png` + `apps/web/public/favicon.ico`, `logo.ico` (real runtime brand assets, byte-copied into `build/` and `assets/`)

The product is **Relish — Powering Creator-Led Commerce**, connecting local creators with local businesses for paid social-media campaigns. Primary surfaces: marketing site (`apps/marketing`), creator inbox + campaign thread (`apps/web`), brand campaign brief + creator browse, payment/contract flows. Core capabilities evidenced by README, packages, and source files: campaign discovery, brief pinning, content review & approval, scheduling, payments, contract generation, and per-platform social proof (Instagram, TikTok, YouTube, X, Facebook, LinkedIn, WhatsApp, Messenger, Pinterest, Snapchat — all represented in `color-theme.ts`).

Preserved source components (outside `context/`) live under `source_examples/` so future agents can inspect the original implementation patterns without re-running the intake.

## When to use this skill

Use this skill when:

- A new project brief says "Relish", "influencer marketing", "creator campaign", or references the `wise-application/` source.
- The user wants a Relish dashboard (creator or brand side), a Relish marketing page, or any Relish-branded surface.
- A reviewer asks to refresh, fork, or extend the Relish design system.
- An agent needs a reference for a specific Relish component (button, badge, sidebar, chat bubble, campaign card).

Do **not** use this skill for:

- Generic SaaS dashboards that do not match the Relish product domain.
- Decks that need a presentation framework (use the `simple-deck` skill instead).
- One-off illustrations or marketing posters (use the `creative` skills).

## How to use

1. **Read `README.md` first** for the package overview, preview manifest, and reuse workflow.
2. **Read `DESIGN.md`** for the visual system: color (hex + HSL ramps), type (Lalezar + Inter), spacing, layout, components, motion, voice, anti-patterns.
3. **Bind `colors_and_type.css`** as the first `<link rel="stylesheet">` in any artifact. It imports the Google Fonts (Inter + Lalezar) and exposes every token. Do not redefine the tokens in the artifact — extend them.
4. **Reference brand assets from `build/`**:
   - `build/relish-logo.svg` — wordmark, dark background.
   - `build/relish-logo-white.svg` — wordmark, light background.
   - `build/relish-brandmark.svg` — round mark (use as favicon, avatar, social-share).
   - `build/relish-logo.png` / `relish-logo@2x.png` — raster lockups.
   - `build/favicon.ico`, `build/logo.ico` — Windows / browser icons.
   - `assets/*` are the same files with plain names for direct `<img>` references.
5. **Compose components from `ui_kits/app/components/`** when the brief calls for a chat-style app surface. Each `.jsx` file exposes a global on `window` (e.g. `window.Sidebar`) — see `ui_kits/app/README.md` for the contract.
6. **Stay inside the type pairing**: display = Lalezar, body = Inter. Do not introduce a third family. Do not use Inter as a display face.
7. **Stay inside the surface palette**: cream background (`#FDFCFC`), teal primary, mint accent. No pastel pinks, no beige washes, no default Tailwind indigo gradients.
8. **Use status colors semantically**: relish = success / approved, notice = info, attention = pending, danger = rejected, lilac = creator-side. Never invert or repurpose.
9. **Re-validate**: run `od tools connectors design-system-package-audit` and resolve every warning before publishing the artifact.

## Design system highlights

- **Two type families only**: Lalezar (display, single weight) + Inter (body, full variable weight range).
- **Two color systems, one truth**: hex brand scale (the canonical primary, relish, notice, attention, danger, lilac) + HSL ramps (50 → 950, for tints, borders, alphas).
- **Semantic role aliases**: `--role-bg`, `--role-surface`, `--role-fg`, `--role-primary`, `--role-accent`, `--role-success`, `--role-info`, `--role-warning`, `--role-danger`, `--role-creator` — the names product code should reach for.
- **Custom shadows**: `--shadow-float` (sticky CTA), `--shadow-popover` (dropdowns), `--shadow-modal` (modals). No drop-shadows on text or icons.
- **Custom screens**: `-2xl: 1400px`, `-xl: 1279px`, `-lg: 1023px`, `-md: 767px`, `-sm: 639px` (in addition to the standard `sm/md/lg/xl/2xl`).
- **Locked status vocabulary**: `Pending → Assessing → Approved → Scheduled → In Process → Completed → Posted` (+ `Passed`, `Uncompleted`).
- **Social platform colors**: Instagram, TikTok, YouTube, X, Facebook, LinkedIn, WhatsApp, Messenger, Pinterest, Snapchat.
- **Real brand assets**: preserved byte-for-byte under `build/` (canonical filenames) and `assets/` (plain aliases).

## Agent guardrails

When generating Relish surfaces, an agent must:

- ✅ Load `colors_and_type.css` as the only token source.
- ✅ Use Lalezar for display, Inter for body. No third family.
- ✅ Use the locked status vocabulary for campaign states.
- ✅ Reference `build/relish-logo.svg` or `build/relish-brandmark.svg` — never redraw.
- ✅ Use the cream surface `#FDFCFC` as the default canvas, not pure white or warm beige.
- ✅ Stay inside the brand palette: teal primary, mint accent, soft status colors.

When generating Relish surfaces, an agent must **not**:

- ❌ Substitute the Relish logo with a generic wordmark or icon.
- ❌ Use pastel pinks, peach, or beige AI-canvas backgrounds.
- ❌ Add drop-shadows to text or icons.
- ❌ Introduce indigo / violet / fuchsia accents.
- ❌ Use emoji as product UI icons.
- ❌ Re-author the sidebar, composer, or campaign list from scratch when `ui_kits/app/components/` already has the canonical modules.
- ❌ Output a generic "design system dashboard" with platform toggles, viewport switchers, or "demo controls" — those belong in the Open Design viewer, not in Relish product surfaces.

## Quick reference

| Need                            | Reach for                                                           |
|---------------------------------|---------------------------------------------------------------------|
| Color tokens                    | `colors_and_type.css` → `--color-*` and `--role-*`                  |
| Logo (wordmark)                 | `build/relish-logo.svg` / `assets/logo.svg`                         |
| Brandmark (icon)                | `build/relish-brandmark.svg` / `assets/brandmark.svg`               |
| Display headline                | `class="font-display"` (Lalezar)                                    |
| Body copy                       | `class="font-body"` (Inter)                                         |
| Primary action                  | `class="bg-primary-500 text-white"` (teal `#062D34`)                |
| Success / "go" affordance       | `class="bg-relish-main text-primary-500"` (mint `#5BF993`)         |
| Status pill                     | `class="bg-{success,info,warning,danger,lilac}-100 text-…-700"`     |
| Card surface                    | `class="bg-surface-details-light rounded-lg"`                      |
| Container width (default app)   | `max-w-[1536px]`                                                    |
| Full-height page                | `min-h-[calc(100dvh-6rem)]` (`--page-height`)                       |
| Tabular numerals                | `class="font-variant-numeric tabular-nums"`                         |

## Reuse workflow

1. Copy `colors_and_type.css` into the consuming project's CSS entry.
2. Copy the JSX modules from `ui_kits/app/components/` that the brief needs.
3. Reference `build/relish-*.svg` for any branded glyph.
4. Drop the artifact into the consuming project's `/public/` or `/static/` so the asset paths resolve.
5. Run `od tools connectors design-system-package-audit` before publishing.
