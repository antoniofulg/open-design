# Creatista applied UI kit

An interactive, build-free interface kit that composes the extracted design tokens into the two
surfaces the source project actually ships behind login: the authenticated marketplace (Discover,
conversation, agreements, account) and the restricted `/ops` operations console.

No bundler, no framework, no install step. Every component is a plain browser script that returns
an HTML string and assigns itself to `window`, so `index.html` can compose them directly and any
new artifact can copy one file at a time.

## Structure

```
ui_kits/app/
├── index.html              entry surface — token link, kit CSS, state, bootstrap, static fallback
├── README.md               this file
└── components/
    ├── App.js              the shell: topbar, profile switcher, destinations, glass bars, /ops frame
    ├── MarketBanner.js     market status banner — forming / pioneer_beta / active
    ├── CreatorCard.js      the professional card — bleed 4/5 media, distance band, navy scrim
    ├── Composer.js         conversation thread, system items, identity notice, message composer
    └── Sidebar.js          the persistent /ops navigation
```

`index.html` loads `../../colors_and_type.css` for the token layer, then declares the kit's own
component CSS inline. It also restates the token values inline as a fallback, because the 0.20.2
file-tab preview does not resolve sibling stylesheets (see
`docs/design/mockups/preview-css-fix.md`). Those are the same values, not new tokens — if you change
one, change `colors_and_type.css` first and mirror it, never the other way round.

Load order matters in exactly one place: `MarketBanner.js` owns the shared HTML-escape helper the
other components reuse, so it is loaded first.

## Usage

**To review the kit:** open `ui_kits/app/index.html`. The topbar destinations are live — Descobrir,
Conversas, Acordos and Conta each re-render the shell — and the radius chips really re-query the
grid: 5 km narrows six creators to two, and one of those two is a manual-city profile that the radius
filter never excludes, because a manual-city profile takes a city filter instead. In the
conversation, the identity notice blocks the message field until it is acknowledged, and the thumb
action bar takes the place of the navigation, both of which are real product rules.

**To build a new artifact from it:**

1. Copy `colors_and_type.css` (and `fonts/manrope.css`) into the new project and link the first.
2. Copy the component files you need out of `components/`. They have no imports and no dependencies
   on each other beyond the escape helper on `MarketBanner`.
3. Compose them the way `App.js` does — `App` calls `MarketBanner`, `CreatorCard`, `Composer` and
   `Sidebar` and returns one string; the entry file assigns it with `innerHTML` and re-renders on
   state change. Replace that with your framework's render if you have one; the markup contract is
   the part worth keeping.
4. Read the matching section of `../../DESIGN.md` before changing any visual value, and check the
   focused cards under `../../preview/` for the state you are about to draw.

**To port to React:** each `k-*` class maps to one component boundary already, and the source project's
own `source_examples/css/components.css` names its classes after the React primitive that replaces
them (`ui-button` → `button.tsx`, `ui-input` → `input.tsx`). Follow that convention.

## Design notes

Everything here is source-backed. The values come from `docs/design/DESIGN.md` in this workspace and
the resolved literals from `source_examples/css/round-03-marketplace.css` and
`source_examples/css/components.css`. Colors, typography, spacing and radius are consumed as tokens —
the kit declares no colour of its own.

The rules the kit exists to demonstrate, each one non-negotiable in this system:

- **The profile switcher never disappears.** It is present at every breakpoint on every protected
  surface, because the interface never lets someone guess whose name they are acting under.
- **There is no button inside the professional card.** The whole card is a single destination that
  opens the profile. That removes the nested target, widens the touch area far past 44px, and moves
  the access gate to the profile where there is room to explain it.
- **The distance badge shows a band, never an exact distance**, and is absent entirely for a
  manual-city profile — which is also why the radius filter never excludes one.
- **Magenta means connection, selection and brand movement.** It is the 2px active-nav indicator, the
  active-chip border and the current agreement version — never an error, never a destructive action.
  `--accent` carries no text; `--accent-strong` is the fill that does.
- **The thumb action bar replaces the navigation** while a task is open. Both use the same 40% glass
  and 14px blur; only the shape differs, and 18px is computed (12px button + 6px padding), not chosen.
- **Every state carries shape or text as well as colour**, and `prefers-reduced-transparency` drops
  the glass to an opaque surface with a border.
