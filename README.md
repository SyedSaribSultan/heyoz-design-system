# HeyOz Design System

The single place that says how HeyOz looks, feels and behaves, and why.

It's written for two readers at once:

- **Designers and engineers** who need to know what to use and when.
- **AI agents** (Claude, mainly) that build HeyOz screens and components from these docs.

Both readers get the same text. If something only makes sense to one of them, it's written badly. Fix it.

---

## Start here

1. Open the page for what you're working on (see the map below).
2. If you need a value that doesn't exist, **stop**. Don't invent one. Propose it in **[Decisions](docs/decisions.md)**.

**For AI agents, the order of truth:**
1. Screenshots the design owner shares. These are always the newest reference.
2. This folder.
3. Nothing else. The existing codebase is not a source of truth.

If a screenshot and these docs disagree, follow the screenshot and flag the drift so the docs get updated. Never use a raw hex, px or ms value that isn't a token here.

---

## Map

| Page | What it covers | Source | Status |
|---|---|---|---|
| [Colour](docs/tokens-color.md) | 12-step ramps, 21 alpha primitives for disabled states, 173 semantic colours, OKLCH | `tokens/colors.json` | Stable v1 |
| [Typography](docs/tokens-typography.md) | 88 styles | `tokens/typography.json` | Stable v1 |
| [Number](docs/tokens-number.md) | Space, radius, size, stroke | `tokens/number.json` | Stable v1 |
| [Motion](docs/tokens-motion.md) | Durations, easing | `tokens/motion.json` | Stable v1 |
| [Light](docs/tokens-light.md) | Cursor light: on every surface above the background, never on the background or media | `tokens/light.json` | Stable v1 |
| Icons (docs site `/foundations/icons`) | Icon grid, rules, 1,077 HeyOz icons, 2,019 Lucide icons on the grid | `icons/heyoz/` + `lucide-static` | Stable v1 |
| [Button](docs/components/button.md) | 9 types, icon buttons, 2 links, 7 sizes, squircle and pill | `components/button.json` | Draft |
| [Sidebar](docs/components/sidenav.md) | Side nav: expanded / collapsed, states, collapse motion, Ctrl+B, scrolling; every sidebar uses it | `components/sidenav.json` | Stable |
| More components (docs/components/*.md) | Text field, Checkbox, Radio, Switch, Segmented, Tabs, Menu, Select, Tooltip, Popover, Dialog, Toast, Badge, Chip, Avatar, Slider, Progress (D-040 to D-047) | `components/<name>.json` | Draft |
| Tokens Studio export | All tokens for a Tokens Studio import (optional; the HeyOz Figma file already has them as variables) | `figma/tokens-studio.json` (generated) | Stable v1 |
| [shadcn/ui](docs/shadcn.md) | HeyOz in shadcn's variable names: paste-ready `globals.css` for Tailwind v4 | `exports/shadcn/map.json` → `exports/shadcn/globals.css` (generated) | Stable v1 |
| [Decisions](docs/decisions.md) | The judgment calls and why | – | Live |
| [Changelog](docs/changelog.md) | What changed, when, and why | – | Live |
| [State machines](docs/state-machines.md) | The 50 implicit state machines in the code: states, transitions, risks, what was done | – | Audit, 2026-11-13 |

**Status:** *Draft* (open for change) → *Stable* (safe to build on) → *Deprecated* (don't use, see the replacement).
**This repository is the source of truth** (D-002). Every change starts in the source files here. Figma was a one-time starting point; where it differs, the repository wins.

---

## Conventions

**Token names.** Always in `code`, always lowercase, always slash-separated `group/role-state`.
Example: `fill/primary-hover` means group *fill*, role *primary*, state *hover*.
The name says what the token is *for*, never what colour it is. `content/secondary`, not `grey-400`.

**Two layers.** *Primitives* are raw values named by hue and step (`gray/3`, `orange/9`). *Semantic* tokens point at primitives (`surface/secondary → gray/3`). Components only use semantic tokens, so the product is retuned by editing one line.

**Names everywhere are the same.** `gray/3` in the docs is `gray.3` in Tokens Studio, `gray/3` in Figma and `--gray-3` in CSS.

**Padding is inside the border.** A padding is the clear space you see, measured from the inside of the 1px border. Borders are inset shadows, so a bordered surface adds `stroke/1` to its padding in CSS; Figma does the same with strokes included in layout. Things centred in a fixed height, and radius nesting, are measured from the outer edge ([D-048](docs/decisions.md)).

**Writing.** Plain words, short sentences, numbers instead of adjectives ("4.5:1", not "good contrast"). Every rule says why once.

---

## How a change happens

1. **Decide.** Add a record to [Decisions](docs/decisions.md): context, decision, why, cost.
2. **Change the source.** Edit `tokens/*.json` or `components/*.json`, then run `npm run tokens` in `app/`. The build checks the rules.
3. **Check it.** Look at the page on the docs site, and run `npm test` if the editor is touched. Never hand-edit generated files (list below).
4. **Log.** Add an entry to the [Changelog](docs/changelog.md).

If step 2's check fails, the change doesn't ship. A check you didn't run hasn't passed.

---

## Folder

```
heyoz-design-system/
├── README.md                     ← you are here
├── .claude/                      ← Claude Code review gate: agents/repo-sync-reviewer.md, hooks/repo-review-gate.mjs, settings.json (not deployed)
├── tokens/                       ← SOURCE: colors, typography, number, motion, light (.json)
├── components/                   ← SOURCE: component specs (button.json, sidenav.json and 17 more): token references + rules
├── icons/                        ← SOURCE: HeyOz icons exported from Figma (Icons, 25:48) + heyoz.json index
├── docs/
│   ├── decisions.md, changelog.md        ← written by hand
│   ├── tokens-*.md                       ← generated, one per tokens/*.json
│   ├── shadcn.md                         ← generated, from exports/shadcn/map.json
│   └── components/*.md                   ← generated, one per components/*.json
├── figma/tokens-studio.json      ← generated, load into Tokens Studio
├── exports/shadcn/               ← shadcn/ui: map.json (SOURCE) → globals.css (generated); README, example/, preview/
├── app/                          ← Next.js docs site
│   ├── scripts/build-tokens.mjs  ← the build: reads the sources, checks every rule, writes everything generated
│   ├── scripts/build-icons.mjs   ← npm run icons: puts Lucide on the icon grid, prepares the HeyOz icons
│   ├── public/icons/             ← generated icon files and sprites
│   └── src/
│       ├── styles/               ← generated: tokens.css, typography.css, components.css · by hand: motion.css (D-031)
│       ├── tokens/, icons/       ← generated JSON: tokens.resolved.json (server only), components.json (browser), icons.json (icon index)
│       ├── lib/                  ← tk() (applies tokens, records them), rec() (records them), Lucide (the one icon helper), LightField (cursor light)
│       │                            + Light (popover light root), useIndicator (sliding selection), usePresence (exit animations: phase + gen),
│       │                            useDismiss (Esc and outside press, newest layer first), useRoving (arrow-key groups), Inspector (Ctrl + Alt)
│       ├── components/           ← components built from their spec: Button, SideNav, Segmented, Tabs, TextField, Menu, Select, Dialog, …;
│       │                            floating.js = the one placement (flip, clamp, match width) for Menu, Select, Popover, Tooltip and Home's menus
│       ├── docs/                 ← the docs frame: nav.js (the site map + each page's sections), Sidebar, Shell, DocsChrome (search, copy), ui blocks
│       └── app/                  ← routes: / · foundations/* · components/* · screens: home, editor
├── archive/                      ← kept for reference, never deployed (old assets, the archived Figma colour export)
└── current-figma-tokens-11.03.2026/   ← the original Figma export, reference only, never deployed
```

**Generated, never edit by hand:** `app/src/styles/tokens.css`, `typography.css`, `components.css`; `app/src/tokens/*.json`; `docs/tokens-*.md`; `docs/components/*.md`; `figma/tokens-studio.json`; `exports/shadcn/globals.css`, `docs/shadcn.md`; `app/public/icons/`, `app/src/icons/icons.json` (`npm run icons`). Everything else is written by hand.

**How it connects:** `tokens/*.json` + `components/*.json` → `npm run tokens` → CSS variables, type classes, `tokens.resolved.json`, `docs/*.md`, `figma/tokens-studio.json`, `exports/shadcn/globals.css`. The docs site and the components read only the generated files, so every page shows exactly what the sources say.

---

## Run the docs site

```
cd app
npm install
npm run dev        # rebuilds tokens, then serves http://localhost:3000
```

```
npm test           # the editor model's rules (node --test), no UI needed
```

Code: **https://github.com/SyedSaribSultan/heyoz-design-system** (private, branch `main`).

Live: **https://heyoz.syedsarib.com** (Vercel project `heyoz-design-system`, root directory `app`). Deploy from the **repo root** with `vercel deploy --prod` (the build reads `tokens/` and `components/`).

Pages: the site map is `app/src/docs/nav.js` (add a page there). `/foundations` and `/components` redirect to their first page. Screens with demo states: `/editor?scene=none|clip|text|ai|empty|grown` (below 820px wide it switches to the narrow layout). On any page, hold **Ctrl + Alt** and point at something to see its tokens. Press **/** or **Ctrl K** to search pages, sections and tokens; click a token chip to copy it.

`npm run tokens` rebuilds every generated file (it writes only the files whose content changed). `npm run icons` (needs `npm install` once, for `lucide-static`) regenerates the icon files; run it after re-exporting icons from Figma or updating Lucide. The build fails if a rule is broken or a spec points at a token that doesn't exist.

## Working with Claude Code

`.claude/` holds a review gate for agents working in this repository. After any reply that changed, added or removed files here (except `.claude/`, `.vercel/`, `.playwright-mcp/`, `archive/`, the old Figma export and the generated icons), a Stop hook (`.claude/hooks/repo-review-gate.mjs`) has Claude run the **repo-sync-reviewer** agent (`.claude/agents/repo-sync-reviewer.md`): it checks that decisions, specs, generated docs, site pages, README and changelog all match the change, and Claude fixes what it finds before finishing. It runs once per reply and never loops; `/hooks` shows or disables it.

## Add a component

1. Write `components/<name>.json` with `title`, `status`, `css` (`selector` and a unique `prefix`), `anatomy`, `rules` and `parts`. Every `parts` value is a token reference, a set number or `none`; a `type` value is a type style. Behaviour that is not a value (motion, keyboard, scroll) goes in `rules`. Button is the one older format (sizes × types). Size names belong to each component: Button's scale (2xs–2xl) for controls on `size/control`, sm/md for the small controls and cards; say the pixel size in the spec.
2. Run `npm run tokens`. The build checks every reference and writes `docs/components/<name>.md` and one `--<prefix>-*` variable per value on the component's selector (`src/styles/components.css`).
3. Build `app/src/components/<Name>.jsx` from the generated files only, never from raw values.
4. Add its page: one entry in `app/src/docs/nav.js` and a route under `app/src/app/(docs)/components/`.
5. Record the decision in [Decisions](docs/decisions.md) and log it in the [Changelog](docs/changelog.md).

## Tokens in Figma

The HeyOz Figma file (`Heyoz - Design System V1`) holds every token as a Figma variable, created from this repository on 2026-11-19. The variables that were there before the repository, and their text styles, are deleted.

- Collections: `Primitives` (94: 73 plus the 21 `alpha/*` of D-049, hidden from publishing), `Color` (173, one mode, Dark; each an alias of a primitive), `Number` (49), `Typography` (74), `Effect` (7).
- Text styles: 88, named `role/size/weight` (`body/md/regular`).
- Names are the token names (`fill/primary-hover`). Each variable carries its CSS name (`var(--fill-primary-hover)`) and is limited to the properties it belongs on.
- Letter spacing is the one exception: Figma turns a bound number into pixels, so the `font/tracking/*` variables hold the percent for reference and the text styles carry it.

Figma does not follow the repository by itself. When a token changes here, change the variable with the same name in Figma.

### Another file: Tokens Studio (optional)

1. In Figma, open the Tokens Studio plugin.
2. Tools → Load from file → pick `figma/tokens-studio.json`.
3. Styles & Variables → Create variables. Tick the five themes: Primitives, Color · Dark, Number, Typography, Effect.
4. Create styles for Typography to get the 88 text styles.

Component specs are not in the Tokens Studio file; their pages under `docs/components/` list every value.
