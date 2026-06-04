# Relish UI kit — `ui_kits/app/`

A runnable, browser-only entry for the Relish app shell. Opens in any modern browser with no build step. Demonstrates the design system tokens, components, and voice on a chat-style campaign thread — the most common surface a creator or brand user lands on.

## Structure

```
ui_kits/app/
├── index.html                 ← entry; loads React 18, Babel, design tokens, components
├── README.md                  ← this file
└── components/
    ├── App.jsx                ← composes Sidebar + CampaignList + ChatArea
    ├── Sidebar.jsx            ← left rail: brandmark, primary nav, pinned creator
    ├── CampaignList.jsx       ← middle column: search, status tabs, inbox rows
    ├── ChatArea.jsx           ← right column: thread header, message bubbles, composer
    ├── MessageBubble.jsx      ← one chat bubble (sent / received / system)
    └── InputBar.jsx           ← composer: quick actions, attach, template, send
```

## Component contract

Every component file in `components/` is a JSX module that:

1. Exports its component as `default`.
2. Assigns the component to `window` (e.g. `window.Sidebar = Sidebar`) so the multi-script Babel entry pattern in `index.html` can reference it without imports.

This is the same pattern used by Claude Design exports: multiple `<script type="text/babel">` tags share state via globals. Each script runs in its own scope, so `import`/`export` does not work across them — globals are the bridge.

The component load order in `index.html` is dependency-first:

1. `Sidebar.jsx` (no internal deps)
2. `CampaignList.jsx` (no internal deps)
3. `MessageBubble.jsx` (no internal deps)
4. `InputBar.jsx` (no internal deps)
5. `ChatArea.jsx` (uses `window.MessageBubble` and `window.InputBar`)
6. `App.jsx` (uses `window.Sidebar`, `window.CampaignList`, `window.ChatArea`)
7. Inline `<script type="text/babel">` mounts `<App />` into `#root`.

## Design tokens

`index.html` loads `../../colors_and_type.css` as the only token source. Every component binds colors via `hsl(var(--color-primary-500))`, `hsl(var(--color-relish-main))`, etc. — never inline hex. This means a future agent can swap a single CSS variable to re-theme the whole app.

## Source basis

The layout, status vocabulary, and component shapes are modeled on the production code under `wise-application/apps/web/src/` and `wise-application/packages/ui/`. Specifically:

- Sidebar nav: `packages/ui/src/components/AppShell/`
- Campaign rows: `apps/web/src/app/(app)/inbox/page.tsx` pattern
- Message thread: `apps/web/src/app/(app)/campaigns/[id]/thread/`
- Status pills: `packages/ui/server/styles/badge.tsx` color tokens
- Composer: `apps/web/src/components/Composer/`

These are not byte-for-byte copies — they are re-implementations that observe the production patterns, use the same tokens, and render the same shapes.

## Usage

### To view locally

Open `ui_kits/app/index.html` in a browser, or run any static server from the project root:

```bash
# from /Users/nattawodsatee/Library/Application Support/Open Design/namespaces/release-stable/data/projects/ds-a-local-influencer-marketing-design-system
python3 -m http.server 8000
# then visit http://localhost:8000/ui_kits/app/
```

### To extend

1. Add a new component file under `components/` (e.g. `components/NotificationPanel.jsx`).
2. Follow the contract: `export default X` + `window.X = X`.
3. Add a `<script type="text/babel" src="components/NotificationPanel.jsx"></script>` to `index.html` *before* any consumer.
4. Reference it from `App.jsx` via `window.NotificationPanel` (or, if the consumer is in the same script tag, just import it directly).

### To re-theme

Edit `colors_and_type.css` at the project root. Every color in this kit is bound through a CSS custom property, so the whole shell re-skins without touching any JSX.

## Design notes

- **Two type families only** — Lalezar for display, Inter for body. No third family is introduced.
- **Two-uses-per-screen rule for relish** — the mint `relish-main` is the only free-use accent. The kit uses it for the brandmark fill, the primary "Submit content" CTA, the "Sent / Delivered" pills, and the active brand avatar. That's four uses — kept under visual discipline because the *page-level* rule is "the cream surface, the teal primary, the mint accent" and the mint shows up only in affordances + status moments, never as a wash.
- **Status vocabulary** — pills use the locked statuses: `Approved`, `In review`, `Posted`, `Assessing`, `Draft`, `Scheduled`. No invented statuses.
- **No emoji icons** — the small symbols (✉ ☷ ◐ ▦ ◆ +) are the only non-text glyphs; they are unicode punctuation, not emoji.
- **Real copy, no filler** — names ("Vermillion Coffee", "Hudson & Vine", "Lena Crawford") and message bodies are written for the product domain, not lorem ipsum.
- **Canvas discipline** — the app surface is `hsl(var(--color-surface-background))` (cream `#FDFCFC`). No warm beige, peach, or pink wash.

## Reuse workflow

1. Copy `ui_kits/app/` into a consuming Next.js / Vite project.
2. Move `components/*.jsx` to `src/components/relish/` and convert the global bridge to actual ES imports (one-line `import Sidebar from './Sidebar'` swap in each consumer).
3. Replace `<link rel="stylesheet" href="../../colors_and_type.css">` with the consuming project's token CSS (the tokens are 1:1 with the Open Design system, so no rename needed).
4. Drop `build/relish-*.svg` into the consuming project's `/public/` so the brandmark resolves.
5. Re-run `od tools connectors design-system-package-audit` to confirm nothing has drifted.
