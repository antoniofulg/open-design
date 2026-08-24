---
name: creatista-design-system
description: Generate artifacts in the Creatista design system — a Brazilian local marketplace for businesses and creative professionals. Neutral surfaces, navy structure, magenta connection, blue interaction, Manrope over shadcn/ui. Use when building any Creatista screen, prototype, deck or marketing surface, or when a brief asks for this visual language by name.
user-invocable: true
---

# Creatista Design System

**Source context:** This package was extracted from the OpenDesign project *Creatista — Single-role
Freemium Marketplace* (`creatista-single-role-freemium-marketplace`). The evidence is the copied
project itself: `docs/design/DESIGN.md` (the canonical visual spine, with the colour, typography,
radius, spacing, elevation, motion and component maps in its frontmatter), `docs/design/EXPERIENCE.md`
(behaviour, information architecture, voice, rejected patterns), 38 shipped mockups with 17 numbered
correction-round reports, six brand vectors, and the hand-written component vocabulary in
`source_examples/css/components.css`. No repository or external folder was linked — the copied
project files are the source of truth, and `context/provenance.md` records exactly what was read.

**What's inside:** `DESIGN.md` (the rules), `colors_and_type.css` (the reusable token layer — colours,
type roles, radius, spacing, elevation, motion), `tokens.css` (the source project's own generated
colour layer, preserved), `fonts/manrope.css` (the font binding), `assets/` (six logo vectors, the
portfolio hero photograph, reference and evidence captures), `source_examples/` (the 35 KB component
vocabulary, seven per-round stylesheets, three behaviour scripts, five whole shipped screens),
`preview/` (nine focused review cards) and `ui_kits/app/` (an applied interface kit with five modular
components). There is no `build/` directory because the source evidence contains no runtime icon set.

**When to use this skill:** any time you are designing or building a Creatista surface — a marketplace
screen, an onboarding flow, a conversation or agreement view, the `/ops` console, a public acquisition
or pricing page, an app prototype, a deck, or production interfaces that must match the shipped
product. Also use it when a brief asks for "neutral surfaces, navy structure, magenta connection" or
names Creatista directly. Do not use it as a generic marketplace theme for an unrelated product: the
magenta reservation, the trust-label architecture and the distance-band rules are product decisions,
not decoration.

**How to use:**

1. Read `DESIGN.md` before drawing anything. Its Anti-patterns section is the fastest way to tell a
   preference from a violation.
2. Link `colors_and_type.css` first in every artifact and consume tokens — never write a raw hex.
   `fonts/manrope.css` carries the Manrope binding; four static weights, no fifth.
3. Copy the component files you need from `ui_kits/app/components/` (`App.js`, `MarketBanner.js`,
   `CreatorCard.js`, `Composer.js`, `Sidebar.js`) or follow their markup contract in your own
   framework. `ui_kits/app/index.html` shows them composed and interactive.
4. Check the matching card in `preview/` for the state you are about to draw — colour, typography,
   spacing, radius and elevation, buttons and forms, marketplace surfaces, brand assets, applied
   surfaces. `README.md` lists all nine.
5. Use the real brand files from `assets/logo/` and the real implementation in `source_examples/`
   rather than redrawing anything.
6. Write product copy in Brazilian Portuguese, in Brazilian number format, and never promise what the
   product cannot prove.

**Design system highlights:**

- **Colours.** ~70% neutral surfaces, ~20% structural colour, ~10% accent — a composition rule, not a
  suggestion. Navy `#080830` is structure; electric blue `#0060FF` is interaction. Magenta exists as
  two tokens because no single hue clears 4.5:1 against both white and navy: `#F81868` (`accent`)
  goes where there is no text, `#E00055` (`accent-strong`) is the fill that carries white text at
  4.88:1. Magenta never means error or a destructive action. There are no gradients.
- **Typography.** Manrope in 400 / 500 / 600 / 700 and nothing else, replacing shadcn's Geist Sans.
  Eight roles from Display 48/56 to Caption 12/16. Vertical rhythm belongs to the role, not the page.
  Tabular numerals are mandatory on price, distance, count and date. Every button declares
  `line-height: 1.25`.
- **Spacing and layout.** Base-4 scale; 16px component padding, 24px card interior, 32px page
  grouping, 48px section separation. Three grid stages — 4 / 8 / 12 columns, content to 1280px.
  Mobile at 390px is the primary design viewport.
- **Radius and shadows.** 8 / 12 / 16 / 24 / pill, more generous than shadcn on purpose. The inner
  radius is always smaller than its container's, and a single-child container computes its radius
  (content + padding) rather than choosing one. A 1px border comes before any shadow; three shadows
  exist and the third is for dialogs only.
- **Icons and imagery.** Rounded linear icons, 2px stroke at 24px and 1.5px at 16–20px. Photography
  is real local work in natural light — never generic stock, never hand-drawn illustration.
- **Interaction.** 120 / 180 / 240 / 360ms with four named curves. Hover moves the background, never
  the foreground and never the layout. Focus is a 2px ring with offset that survives hover. Every
  state carries shape or text as well as colour. WCAG 2.2 AA throughout, with one accepted and scoped
  deviation on the dimmed glass nav icon.
- **Product rules that read as visual rules.** No button inside the professional card. No generic
  verified seal. No exact distance and no map with a pin. No filename on any media surface. No
  infinite scroll in the catalogue. The secondary action precedes the primary one in every form.
