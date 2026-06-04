---
name: relish-design-system
description: Relish — a complete Open Design design system package for the local influencer marketing platform. Includes canonical DESIGN.md, colors_and_type.css, preview cards, source-evidenced brand assets, and a chat-style UI kit demo.
user-invocable: true
tags:
  - design-system
  - relish
  - influencer-marketing
  - creator-economy
  - tailwind
  - nextjs
  - react
source: wise-application (Next.js 14 monorepo)
category: Custom
surface: web
---

# Relish — Design System Package

> A reusable, source-evidenced design system for **Relish**, a local influencer marketing platform that connects creators with local businesses for paid social-media campaigns.

This package is the canonical reference for any future Open Design project that needs to render Relish surfaces. It is grounded in the actual production codebase at `wise-application/` (Next.js 14 + Tailwind + custom monorepo) — every color, font, component class, and breakpoint is copied from real source files, not invented.

---

## Product Overview

**Relish — Powering Creator-Led Commerce.** Relish is a two-sided local influencer marketing platform: a creator side and a brand side, with a marketing site on top. This product helps local creators and local businesses discover each other, run paid social-media campaigns together, and manage content review, scheduling, and payouts in one workspace. Every screen, every component, and every token in this package is grounded in a real surface from one of those three apps.

### Source product

| Source folder / file                                       | Role in the product                                                |
|-----------------------------------------------------------|--------------------------------------------------------------------|
| `wise-application/apps/web/`                              | Creator + brand dashboard (inbox, campaign thread, calendar, pay)  |
| `wise-application/apps/marketing/`                        | Public Relish marketing site (landing, sign-up, content)            |
| `wise-application/packages/ui/`                           | Shared component library (`@repo/ui`) used by both dashboards      |
| `wise-application/packages/tailwind-config/`              | Token + Tailwind plugin source-of-truth (`color-theme.ts`, `index.ts`) |
| `wise-application/apps/web/src/assets/relish-*`           | Real brand assets copied into `build/` and `assets/`               |
| `wise-application/apps/web/public/favicon.ico`, `logo.ico`| Favicon + Windows icon                                              |

Source repository: `wise-application/` — a local Next.js 14 monorepo. See `context/local-code/wise-application.md` (32 KB intake note) and `context/local-code/wise-application/files/` (mirrored source tree) for the full provenance.

### Primary UI surfaces (as shipped in the source)

- **Creator dashboard** — browse nearby campaigns, apply, track application status, post content, get paid.
- **Brand dashboard** — publish a campaign brief, review incoming creator applications, approve scheduling, approve submitted content.
- **Marketing site** — SEO landing pages, content marketing, sign-up funnels.
- **Chat-style campaign thread** — the canonical collaboration surface; brands and creators message inside a per-campaign thread, with a pinned brief at the top, message bubbles, and a composer with quick actions. (This is the surface the `ui_kits/app/` kit demonstrates.)

### Core capabilities (evidenced by source files)

- Campaign discovery (geographic + budget filters).
- Application lifecycle tracked through a locked status vocabulary (`Pending → Assessing → Approved → Scheduled → In Process → Completed → Posted`).
- Social account linking for Instagram, TikTok, YouTube, X, Facebook, LinkedIn, WhatsApp, Messenger, Pinterest, Snapchat (per-platform colors live in `color-theme.ts`).
- Calendar / scheduling (FullCalendar + Relish chip layer).
- Content review — brands approve creator-submitted posts against the pinned brief.
- Payments + contracts — creator payout and SOW flows share the same UI kit.
- Role-aware navigation — the same `Sidebar`/`App` shell serves creators and brands; the role is a runtime prop.

### Reuse workflow (entry point for agents)

1. Open a new project and confirm it is on the Relish design system.
2. Load `colors_and_type.css` (CSS-only drop-in; no JS runtime required for the tokens).
3. Compose screens with the `ui_kits/app/components/` React modules, or with the `btn` / `badge` / `field` / `typo` classes copied into a non-React project.
4. Bind brand assets from `build/relish-logo.svg` (wordmark) or `build/relish-brandmark.svg` (mark) — do not redraw or substitute.
5. Stay inside the locked type pairing (Lalezar + Inter) and the cream surface — do not introduce new fonts, neutrals, or gradients.

---

## What is inside

| Path                          | Purpose                                                                                  |
|-------------------------------|------------------------------------------------------------------------------------------|
| `DESIGN.md`                   | Canonical rules document (product context, color, type, spacing, components, voice)     |
| `colors_and_type.css`         | Single source-of-truth token file (HSL ramps, brand hex, semantic roles, font import)    |
| `README.md`                   | This file — package guide, preview manifest, reuse workflow                              |
| `SKILL.md`                    | Agent-usable skill entry (frontmatter + `How to use` for future agents)                  |
| `build/`                      | Real Relish runtime assets (logo, brandmark, favicon) — copy byte-for-byte              |
| `assets/`                     | Convenience aliases of `build/` for direct previews and `<img>` references               |
| `preview/`                    | 10 focused, reviewable cards (colors, type, spacing, components, brand assets)           |
| `ui_kits/app/`                | Applied interface kit: chat-style Relish app shell, runnable in browser via Babel/JSX   |
| `context/`                    | Source intake evidence (snapshot of `wise-application/`, plus GitHub/local notes)        |
| `source_examples/`            | Reusable source-backed examples (action-button, badge, layout, use-form, route)          |

---

## Source context

The Relish design system is reverse-engineered from the **`wise-application/`** monorepo. Key source files (all mirrored under `context/local-code/wise-application/files/`):

- `apps/marketing/src/app/layout.tsx` — page metadata, providers, marketing shell.
- `apps/marketing/src/app/globals.css` — full `--color-*` HSL ramps (50 → 950), `.hero-background` treatment, prose rules.
- `packages/tailwind-config/color-theme.ts` — canonical hex brand scale (primary, relish, notice, attention, danger, lilac, surface, text, socialMedia).
- `packages/tailwind-config/index.ts` — Tailwind theme extension: font families, screens (`-2xl/-xl/-lg/-md/-sm`), shadows (`shadow-float/popover/modal`), animations.
- `packages/ui/server/styles/*.tsx` — the production class map: `btn.tsx`, `action-button.tsx`, `badge.tsx`, `breadcrumbs.tsx`, `field.tsx`, `typo.tsx`, `rich-text.tsx`.
- `packages/ui/src/styles.css` — global base layer, custom `.loader`, prose styles.
- `packages/ui/src/layout.tsx` — container width constants.
- `apps/web/src/assets/Relish Logo (1).svg` — canonical wordmark.
- `apps/web/src/assets/relish brandmark (1).svg` — the round mark.
- `apps/web/public/favicon.ico`, `logo.ico` — favicon + Windows icon.

Source repository reference: `wise-application/` (Next.js 14 monorepo — `apps/marketing`, `apps/web`; `packages/ui`, `packages/tailwind-config`).

---

## Package contents

### Documentation
- `DESIGN.md` — visual system rules (read this first).
- `README.md` — this file.
- `SKILL.md` — agent-usable skill entry with `How to use`.

### Tokens
- `colors_and_type.css` — the only token file. Use it.

### Brand assets (`build/` + `assets/`)
| Source file                                         | build/                        | assets/ alias    |
|-----------------------------------------------------|-------------------------------|------------------|
| `apps/web/src/assets/Relish Logo (1).svg`           | `build/relish-logo.svg`       | `assets/logo.svg`  |
| `apps/web/src/assets/relish brandmark (1).svg`      | `build/relish-brandmark.svg`  | `assets/brandmark.svg` |
| `apps/web/src/assets/logo-white.svg`                | `build/relish-logo-white.svg` | `assets/logo-white.svg` |
| `apps/web/src/assets/logo.png`                      | `build/relish-logo.png`       | `assets/logo.png` |
| `apps/web/src/assets/_logo.png` (2×)                | `build/relish-logo@2x.png`    | —                |
| `apps/web/public/favicon.ico`                       | `build/favicon.ico`           | `assets/favicon.ico` |
| `apps/web/public/logo.ico`                          | `build/logo.ico`              | —                |

Both directories are populated. `build/` preserves source filenames and intent (canonical / runtime); `assets/` exposes plain-name aliases for previews and `<img>` references.

### Previews
See **Preview Manifest** below.

### UI kit
- `ui_kits/app/index.html` — runnable browser entry.
- `ui_kits/app/components/App.jsx` — composed shell.
- `ui_kits/app/components/Sidebar.jsx` — primary nav.
- `ui_kits/app/components/CampaignList.jsx` — campaign rail.
- `ui_kits/app/components/ChatArea.jsx` — message thread.
- `ui_kits/app/components/MessageBubble.jsx` — single message.
- `ui_kits/app/components/InputBar.jsx` — composer.
- `ui_kits/app/README.md` — kit guide.

### Evidence (read-only)
- `context/source-context.md` — original product brief and design principles.
- `context/local-code/wise-application.md` — intake evidence note (32 KB, summary + manifest).
- `context/local-code/wise-application/files/...` — mirror of the source tree.
- `source_examples/` — copy of high-signal source components preserved outside `context/`.

---

## Preview Manifest

Each `preview/*.html` is a focused, self-contained card. Reviewers should open them in this order to walk the system from atoms to applications.

| # | Path                                                       | Inspect…                                                                                            | Demonstrates                                                              |
|---|------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| 1 | `preview/colors-primary.html`                              | The hex brand scale, hue-by-hue                                                                     | `primary`, `relish`, `notice`, `attention`, `danger`, `lilac`, `text`, `surface` ramps |
| 2 | `preview/colors-theme-light.html`                         | The full HSL light theme (primary + info + underlying + warning + error + lilac + success + base + relish) | Tailwind `<alpha-value>` pattern, light-mode defaults |
| 3 | `preview/colors-theme-dark.html`                          | The dark theme surface treatment (text, foreground, surface roles swapped)                          | Dark-mode token roles                                                     |
| 4 | `preview/typography-specimens.html`                       | Lalezar display, Inter body, the full type scale, headlines + body + caption + numbers              | Font loading, scale (2xs → 9xl), heading rhythm, tabular numerals          |
| 5 | `preview/spacing-tokens.html`                              | 4 pt spacing scale, page-height, container widths                                                   | Spacing rhythm                                                            |
| 6 | `preview/spacing-radius.html`                              | Radius scale (sm → 2xl → full) across cards, buttons, badges, avatars                                | Radius posture                                                            |
| 7 | `preview/spacing-shadows.html`                             | `shadow-float`, `shadow-popover`, `shadow-modal` in real use                                         | Elevation discipline                                                      |
| 8 | `preview/components-buttons.html`                         | Button variants × colors × sizes × radius (28 card grid)                                            | Source-backed `btn.tsx` class map                                          |
| 9 | `preview/components-inputs.html`                           | Inputs, fields, helper text, error states, focused/disabled                                          | Source-backed `field.tsx` + `typo.tsx`                                     |
| 10 | `preview/brand-assets.html`                               | Live `<img>` / `<object>` / CSS `url(...)` of the preserved `build/` and `assets/` files            | Real `relish-logo.svg`, `relish-brandmark.svg`, `relish-logo-white.svg`, `favicon.ico` |

> **Note for reviewers:** if a preview path is added or renamed, update this table so it stays synchronized with the actual `preview/` directory.

---

## Source provenance

- **Intake command:** `od tools connectors local-design-context --path '/Users/nattawodsatee/Desktop/Project/wise-application' --output context/local-code/wise-application.md`
- **Read method:** local file system (no GitHub connector — the source is a local-only folder).
- **Evidence note:** `context/local-code/wise-application.md` (32 KB, 856 lines, includes a snapshot manifest).
- **Snapshot mirror:** `context/local-code/wise-application/files/...` (a working tree of the source code so any agent can inspect the original).

The brand assets in `build/` are byte-for-byte copies of the original SVGs/PNGs/ICOs — they were not re-drawn, re-encoded, or optimized. Fonts are loaded from Google Fonts (Inter + Lalezar); no local font files exist in the source.

---

## How to use this package

1. **Read `DESIGN.md` first** — it is the canonical rules document. Every preview, UI kit, and downstream project must obey it.
2. **Use `colors_and_type.css` as the only token file** — copy it into your project's CSS entry. Do not edit token values; if you need a new token, add it to `colors_and_type.css` and update `DESIGN.md`.
3. **Reference brand assets from `build/`** — not from `assets/` (which is a convenience alias). The path intent is preserved in `build/`.
4. **Compose UI from `ui_kits/app/components/`** — copy the JSX modules you need; do not re-author the sidebar, composer, or campaign list from scratch.
5. **Re-validate with the audit** — before opening a PR or merging, run `od tools connectors design-system-package-audit` and resolve every warning.

---

## Anti-patterns (cheat sheet)

- ❌ Pastel beige / peach / pink AI-canvas backgrounds.
- ❌ Emoji feature icons in product UI.
- ❌ Inter as a display face (display is Lalezar; body is Inter).
- ❌ Tailwind v3 default indigo/violet gradients.
- ❌ "Feature One / Feature Two" copy or invented metrics.
- ❌ Designer chrome (platform toggles, viewport switchers, "demo controls") in product surfaces.
- ❌ Re-drawn or substituted logos.
- ❌ Drop-shadow on text or icons.
- ❌ Borders thicker than 1 px in product UI.

The full anti-pattern list is in `DESIGN.md §9`.

## Provenance

Formalized by Open Design from candidate 37670a93-e20a-48a3-b5e8-0614db534173.
