# Creatista Design System

> Neutral surfaces, navy structure, magenta connection, blue interaction. Manrope over shadcn/ui.
> Extracted from the OpenDesign project **Creatista — Single-role Freemium Marketplace**
> (`creatista-single-role-freemium-marketplace`), a Brazilian local marketplace for the Cariri region.

**Authority.** This file is the canonical rules document for the packaged design system. It is a
faithful English consolidation of the source project's own spine — `docs/design/DESIGN.md` (visual)
and `docs/design/EXPERIENCE.md` (behavioural) — plus the vocabulary that 38 shipped mockups actually
resolved to. Where a value here disagrees with a mockup, the value here wins; where it disagrees with
the source `docs/design/DESIGN.md`, that file wins and this one is stale and must be corrected.

## Provenance

Everything in this document is read from files that live in this workspace. No token was invented.

| What | Where it came from |
|---|---|
| Colour, type, radius, spacing, elevation, motion scales | `docs/design/DESIGN.md` frontmatter (`colors`, `typography`, `rounded`, `spacing`, `elevation`, `motion`, `components`) |
| Emitted light/dark token layer | `tokens.css` — generated whole from the above; byte-identical copy at `source_examples/css/tokens.css` |
| Component vocabulary and its resolved literals | `source_examples/css/components.css` (35 KB, hand-written, never generated) |
| Applied surface CSS per release round | `source_examples/css/round-03-marketplace.css`, `round-04-conversations.css`, `round-05-billing-portfolio.css`, `round-07-activation.css`, `round-08-freemium.css`, `round-11-reconciliation.css`, `account-settings.css` |
| Whole shipped screens | `source_examples/screens/landing.html`, `agreements.html`, `agreement-detail.html`, `notifications.html`, `design-system.html` |
| Behaviour, IA, voice, rejected patterns | `docs/design/EXPERIENCE.md` |
| Brand marks | `assets/logo/*.svg` (six transparent vectors, copied from `docs/design/imports/`) |
| Correction rounds that produced the hard rules | `docs/design/mockups/design-round-01…17-report.md` |
| Reference captures reviewed during onboarding design | `assets/references/*` |

Known gaps, stated rather than papered over: there is **no runtime icon set** (no app icon, installer
icon or tray icon) anywhere in the evidence, so this package ships no `build/` directory. There are
**no font binaries** either — Manrope is loaded from Google Fonts over an absolute URL in every
mockup, so `fonts/manrope.css` preserves the declaration rather than a payload. The named 24px icon
set is defined by rule (rounded linear, 2px stroke at 24px, 1.5px at 16–20px) but was never drawn.

## Product Context

Creatista connects local businesses with creative professionals — photographers, videographers,
editors, models — inside a single Brazilian region. The audience is a shop owner opening the product
on a phone, standing at the counter, between two customers, on mediocre 4G. That single sentence
decides most of the design: **mobile at 390px is the primary design viewport**, and every surface is
drawn there first and expanded outward, never squeezed inward.

Three surfaces, one responsive web app:

1. **Public acquisition** — home, "for businesses", "for professionals", pricing, regional coverage,
   legal. No searchable catalogue, no work prices, no chat, no exact location.
2. **Authenticated marketplace** — Discover, professional profile, business profile, conversations,
   agreements, billing and access, notifications, account and privacy. Bottom tab bar on mobile,
   topbar on desktop.
3. **Restricted operations (`/ops`)** — report queue, report detail, impersonation comparison, media
   review, market state, audit log. This is the one surface with a persistent sidebar instead of the
   topbar, and that divergence is deliberate: operations is an internal tool and should look like one.

Two product principles govern every protected surface and both have visual consequences:

- **The acting profile is explicit and permanent.** The profile switcher appears on every protected
  surface and never disappears at any breakpoint. The interface never lets someone guess whose name
  they are acting under.
- **The interface only asserts what Creatista has proved.** There is no generic "verified business"
  seal. Authentication, profile authority, contact verification, social-account control and
  reputation are separate dimensions, displayed separately, each as its own trust label.

The system inherits **shadcn/ui in full** and specifies only the brand layer. `Dialog`, `Sheet`,
`Popover`, `DropdownMenu`, `Tabs`, `Toast`, `Separator`, `Skeleton`, `Avatar`, `Tooltip` and
`Command` keep their upstream visual specs. Customising them is explicitly against the discipline.

## Color & Palette

The composition ratio is a rule, not a suggestion: **~70% neutral surfaces, ~20% structural colour,
~10% accent**. A screen that exceeds that last tenth is shouting.

### Brand primitives

| Token | Value | Role | Measured contrast |
|---|---|---|---|
| `--brand-navy` | `#080830` | Body text, primary buttons, navigation, light-theme structure | 19.31:1 on white |
| `--brand-magenta` | `#f81868` | Connection, selection, brand movement, active nav indicator | decorative — carries no text |
| `--brand-blue` | `#0060ff` | Links, focus ring, active indicators | 5.10:1 on white |
| `--brand-black` | `#000000` | Dark-theme page background | — |
| `--brand-white` | `#ffffff` | Light-theme page background | — |

### Neutral ramp

`--neutral-900 #151522` high-emphasis text and dark elevated surface · `--neutral-700 #3d3d52`
strong metadata, dark-theme border · `--neutral-500 #6e7085` soft text and placeholders, 4.86:1 on
white · `--neutral-300 #c7cad6` borders and dividers, **never text** · `--neutral-100 #f4f5f8`
subtle surfaces, cards, section backgrounds.

### The two magentas — an arithmetic decision, not a preference

No magenta hue clears 4.5:1 against white *and* against navy at the same time: the product of the
two contrasts caps near 21, and `#f81868` already spends 19.3. So the palette splits:

- **`--accent` `#f81868`** — the brand magenta, untouched. Lives where **there is no text**: active
  nav indicator, selection border, banner rule, the logo's bridge, charts, illustration.
- **`--accent-strong` `#e00055`** — the fill magenta, 6% darker and visually indistinguishable beside
  the first. Lives where **text sits on it**: accent button, filled badge, active chip. White text at
  4.88:1, full AA.

Body text never goes on `--accent`. An accent button is `--accent-strong` with white text.

### Semantic roles

| Role | Light | Dark | Meaning |
|---|---|---|---|
| Success | `#15803d` | `#4ade80` | completed, verified, finished |
| Warning | `#b45309` | `#fbbf24` | review needed, pending risk |
| Destructive | `#b91c1c` | `#f87171` | destructive, error, blocking |
| Info | `#1d4ed8` | `#93c5fd` | system information that is not a primary link |

The brand guide computed those four against white only; on `#000000` they fail. The dark variants
were derived to recover AA (~11.9:1, ~12.4:1, ~7.6:1, ~11.6:1 respectively) and they **invert the
pair**: the foreground on a dark semantic fill is navy, not white.

### Theme roles

| Role | Light | Dark |
|---|---|---|
| Page background | `#ffffff` | `#000000` |
| Elevated surface | `#f4f5f8` | `#151522` |
| Body text | `#080830` | `#ffffff` |
| Soft text | `#6e7085` | `#c7cad6` |
| Border | `#c7cad6` | `#3d3d52` |
| Focus and link | `#0060ff` | `#8db5ff` |

### The one documented exception

The public acquisition landing (`source_examples/screens/landing.html`) is the only page allowed a
warm surface, and it comes as a package of three page-local values — `--paper #f4efe6`,
`--paper-deep #e8dfd1`, `--accent-text #c00048`. They are **not system tokens**: the generator does
not emit them, no generated sheet carries them, and the landing declares them itself. The third one
is not decoration — on `#f4efe6`, `--accent-strong` measures 4.26:1 and fails, while `#c00048`
measures 5.50:1 and passes. Granting the warm surface without the third magenta would grant a
contrast failure with it. Any other page declaring one of the three is a gate error.

There are **no gradients** in the system. Visual richness comes from real photography of local work
and from the rounded geometry — never from an interface gradient. The only gradient-shaped values in
the codebase are the navy scrim over portfolio media and the translucency of the floating glass bars.

## Typography

**Manrope**, weights 400 / 500 / 600 / 700, and nothing else. It replaces shadcn's Geist Sans in
every role. Fallback: `Inter, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`.

The wordmark is bespoke lettering. It matches no font and **must never be retyped** in Manrope or
anything else — use the masters in `assets/logo/`.

| Role | Size / line-height | Weight | `margin-bottom` | Use |
|---|---|---|---|---|
| Display | 48 / 56 px | 700 | 24px | Landing hero, campaign |
| H1 | 40 / 48 px | 700 | 16px | Main page title |
| H2 | 32 / 40 px | 700 | 12px | Sections, dashboards |
| H3 | 24 / 32 px | 600 | 8px | Cards, panels, subsections |
| Title | 20 / 28 px | 600 | 8px | Dialogs, content groups |
| Body | 16 / 24 px | 400 | — | Main reading, form help |
| Small | 14 / 20 px | 400–500 | — | Metadata, secondary UI |
| Caption | 12 / 16 px | 500–600 | — | Labels, badges, annotations |

Rules that hold on every screen:

- **Vertical rhythm belongs to the type role, not to the page.** The `margin-bottom` column above is
  normative and comes out of the spacing scale, so hierarchy shows up in space as well as in size and
  no surface has to arbitrate its own. Space *above* a heading is the containing section's decision.
- **Never put a type-role class inside a choice control.** Inside `.selectable`, `.chip` and similar,
  use a local class. The role's `margin-bottom` collides with the container's `gap` and overlaps the
  labels — this is a defect that was actually reported and fixed, not a hypothetical.
- Sentence case in headings and buttons. Caps only on short labels.
- Body lines between 45 and 75 characters.
- `font-variant-numeric: tabular-nums` is **mandatory** on price, distance, count, date and any
  comparison table. `R$ 79,90`, `R$ 399,90`, `25 km`, `06/09/2026`, `14h30` and the 7- and 14-day
  windows appear everywhere, and misaligned digits are visible.
- Maximum three weights per screen. Minimum body size 14px; default 16px.
- Every button declares `line-height: 1.25`. Inheriting the 1.5 body value inflates the text box and
  crushes two-word labels like `Declarar conclusão` against the edges. Button height comes from
  `min-height`; `line-height` exists for the text, not the block.

`display-tight` (weight 650, `letter-spacing: -0.065em`, `line-height: 0.92`,
`font-size: clamp(3rem, 10vw, 6.5rem)`) is an **optional campaign role**, not the default display. It
is reserved for public acquisition copy and needs the Manrope variable font instead of the four
static cuts, so adopting it has a real payload cost.

## Spacing & Layout

Base-4 scale: `4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 · 80`. 16px is default component padding, 24px is
card interior, 32px is page grouping, 48px is section separation, 80px is hero breathing room.

| Viewport | Columns | Gutter | Margin | Orientation |
|---|---|---|---|---|
| Mobile `< 768px` | 4 | 16px | 16px | One main task per screen; cards stacked |
| Tablet `768–1199px` | 8 | 20px | 24px | Two columns when the relation is useful |
| Desktop `≥ 1200px` | 12 | 24px | 32–64px | Content to 1280px |

Long forms — profile onboarding, proposal, checkout — stay in a comfortable reading column even on
desktop and never run edge to edge. The proposal composer caps at 640px; the auth shell at 480px; the
legal template runs a 240px table of contents beside a 720px content column.

Whitespace is what makes a dense marketplace feel navigable. The neutral surfaces carry 70% of the
composition precisely so magenta means something when it does appear.

### Radius

`8px` inputs, compact controls, badges · `12px` buttons, menus, small cards · `16px` main cards,
dialogs, drawers · `24px` hero containers and bottom-sheet top corners · `9999px` pills and avatars.

Two rules make the scale behave:

- **In nested components the inner radius is always smaller than the container's.** Media inside a
  card uses 12px inside 16px.
- **A container wrapping a single element computes its radius, it does not choose one:** content
  radius plus padding. That is how the thumb action bar lands on 18px from a 12px button with 6px of
  slack. Only containers holding variable content — card, dialog, drawer — pick from the scale. The
  corollary is worth writing down: **the button never changes radius because of its container.** If a
  container cannot hold a 12px radius inside it, the container adjusts.

### Elevation

`--shadow-1: 0 1px 2px rgb(8 8 48 / 8%)` subtle separation · `--shadow-2: 0 8px 24px rgb(8 8 48 /
12%)` menus and floating cards · `--shadow-3: 0 20px 48px rgb(8 8 48 / 18%)` dialogs only.

**A 1px border comes before any shadow.** The border is the default separator; shadow enters only
when something genuinely floats over something else. In the dark theme, resolve hierarchy with
surface/border contrast before increasing shadow. **If the hierarchy works without a shadow, the
version without the shadow is the correct one.** There is no decorative depth: no glow, no emboss,
no coloured shadow, no double border.

## Components

### Buttons — one dominant action per region

| Variant | Fill | Text | Radius | Height |
|---|---|---|---|---|
| Primary (`data-variant="default"`) | `--primary` `#080830` | white | 12px | 44px min |
| Accent (`--accent-strong`) | `#e00055` | white, 4.88:1 | 12px | 44px min |
| Outline | transparent, 1px `--primary` border | `--foreground` | 12px | 44px min |
| Ghost | transparent | `--muted-foreground` → `--foreground` on hover | 12px | 44px min |
| Destructive | `--destructive` | white | 12px | 44px min |
| Icon (`data-size="icon"`) | transparent | `--foreground` | 12px | 44 × 44px |

Accent is reserved for match, connection and creator actions. Secondary actions precede primary ones
in the DOM: **Cancel sits left of and before Save / Create / Send / Confirm**, and no `row-reverse`
or `order` may flip it.

### Inputs and forms

44px height, 48px in onboarding and prominent mobile forms. 8px radius, 1px border, persistent label
above the field — the placeholder is an example, never a label. Focus ring 2px `--ring` with 2px
offset. Validation explains how to fix it, and colour is never the only signal. `aria-invalid="true"`
thickens the border to 2px in `--destructive`.

### Navigation

- **Desktop topbar** — logo, destinations, profile switcher, notifications. Active item is navy text
  with a 2px magenta indicator; that indicator is the only magenta in the navigation.
- **Mobile nav bar** — a floating glass pill, 56px tall, inset 16px, 18px above the safe area. Icons
  only, no labels: the active destination is filled inside a 92% capsule of the same material, the
  inactive ones are 60% outline. Every destination carries an `aria-label`, and the surface name
  appears as the screen title under the topbar — that is what replaces the lost label. Content
  reserves 56px plus margin of bottom padding, and matching `scroll-margin-bottom` for SC 2.4.11.
- **Mobile topbar is canonical across every logged-in screen**: 64px tall, brand with no padding, a
  44 × 44px menu button. No per-screen override.
- **`/ops` uses a persistent sidebar**, not the topbar.
- Touch targets minimum 44 × 44px including icon-only, with at least 8px between adjacent targets.

### Creatista-specific components

- **Professional card** — the unit of Discover and the most expressive component in the product.
  Portfolio media **bleeds the whole card** at `4 / 5`, no border, no outer padding. A distance band
  floats at the top; at the base a navy scrim
  (`linear-gradient(to top, rgb(8 8 48 / 88%), rgb(8 8 48 / 65%) 42%, transparent 78%)`) carries a
  32px avatar, name and city in white at no less than 6.27:1. The card shows **the work, not the
  face** — a video editor appears with a scene they cut. **There is no button inside the card:** the
  whole card is a single destination that opens the profile, and `Conversar` lives there. Without
  published media it falls back to the profile photo, then to a `#f4f5f8` surface with the name's
  initial — always at the same height, so the grid never breaks. Hover applies a `--brand-blue`
  outline with offset and does not move the layout.
- **Distance badge** — a pill with the eligible band. Never an exact distance, and entirely absent
  for a manual-city profile. The absence is the correct behaviour, not a hole to fill.
- **Trust label** — outline pill with icon and text, one per proved dimension: `Informado pelo
  perfil`, `Conta social conectada`, `Colaboração confirmada`. Labels never merge into an aggregate
  score, and there is never a generic verified seal.
- **Identity notice** — information block with a 4px `--info` rule on the left, shown before the
  first conversation, carrying the approved Portuguese text verbatim. It blocks sending until both
  sides acknowledge.
- **Media state badge** — every state carries an icon and a label as well as a colour. Uploading and
  Processing use `--info`, Ready uses `--success`, Failed `--destructive`, Quarantined `--warning`.
  `Enviado 100%` never wears the Ready treatment.
- **Market status banner** — `forming` is informative in `--info`; `pioneer_beta` uses an `--accent`
  border over `--muted` and shows the beta price with the date the profile lock ends; `active` shows
  no banner at all.
- **Conversation thread** — messages are bubbles: your own in `--primary`, the counterparty's in
  `--muted`. Disclosures, proposals and agreement versions are **not bubbles** — they are system
  items with a full-width bordered card at 12px radius. That distinction is what makes the thread
  work as evidence instead of as chat.
- **Contact disclosure item** — system item with a `--brand-blue` left rule. An active grant shows
  the exact value; a revoked one stays in the thread with the value suppressed and the revocation
  date, because the revocation is part of the history.
- **Proposal composer** — long form in a 640px reading column, fields grouped into card blocks with
  32px between groups. Compensation and scheduling change shape with the choice: `FIXED` reveals
  local date and time only; `TO_BE_DEFINED` reveals neither. The IANA zone is derived by the system
  and never appears as a field.
- **Agreement version chain** — a vertical connected list. The version in force gets 2px `--accent`;
  superseded ones stay in `--muted-foreground`, **legible, never struck through, never hidden** — the
  immutable chain is the product.
- **Access gate** — block with a 4px `--warning` rule listing the missing conditions as actionable
  items with direct links. Never a generic subscription wall when what is missing is the public card.
- **Filter bar** — radius chips and multi-axis filter chips share one anatomy. The active chip
  combines an `--accent` border with a remove icon, never colour alone. Below 768px the bar scrolls
  horizontally and gains a shortcut chip that opens the bottom sheet.
- **Portfolio carousel** — takes the place of a cover image: the first slide *is* the cover. Up to
  three photos at `4 / 5` with 16px of the next slide peeking. Position indicators below: active is
  an 18px `--accent` bar, the others 6px `--border` dots. 40px arrows over the media on desktop.
  **No surface ever shows a filename** — the thumbnail identifies the item and the state badge says
  where it is in the lifecycle.
- **Thumb action bar** — mobile only. Same material and same position as the mobile nav bar (40%
  glass, 14px blur, 56px), with the primary action full width. It **replaces** navigation while a
  task is open; the two never share the screen. Radius is 18px, computed, not chosen.
- **Bottom sheet** — replaces popover and dropdown below 768px. 24px top corners, 36 × 4px grabber,
  navy overlay at 45%. One level only, and the confirm button names the result: `Ver 12
  profissionais`, not `Aplicar`.
- **Modals are centred.** Side alignment is for panels. A dialog never takes a sheet or drawer class
  unless the flow explicitly calls for a side panel.

## Motion & Interaction

| Token | Duration | Use |
|---|---|---|
| fast | 120ms | Hover, press, micro-feedback |
| standard | 180ms | Menus, tabs, small state changes |
| emphasis | 240ms | Dialogs, drawers, meaningful transitions |
| slow | 360ms | Page reveals, sparingly |
| loader | 1500ms | General loading loop |

Curves: `--ease-standard: cubic-bezier(0.2, 0, 0, 1)` · `--ease-enter: cubic-bezier(0, 0, 0, 1)` ·
`--ease-exit: cubic-bezier(0.3, 0, 1, 1)` · `--ease-elastic: cubic-bezier(0.34, 1.56, 0.64, 1)`,
the last one only in brand moments.

Motion extends the magenta-bridge idea: elements connect, reveal or hand off state. Never ambient
animation competing with the task.

### State hierarchy — verify foreground and background as a pair

| State | Treatment |
|---|---|
| Hover | Changes surface or border; **never moves the layout**. Only under `(hover: hover) and (pointer: fine)` — on touch, `:hover` sticks after the tap. |
| Pressed | Slightly reduced brightness (`filter: brightness(0.94)`), 1px internal translation |
| Focus | 2px `--ring` ring with visible offset, even with hover or selection active |
| Selected | Magenta plus shape — border, icon or text. Never colour alone. |
| Disabled | Reduced contrast and appropriate cursor; critical text stays legible and explains why |
| Loading | Width preserved, label swapped for a compact loader plus accessible state text |

Text contrast after a state change is never lower than in the default state: 4.5:1 for normal text,
3:1 for large text and icons. Hover moves the background, not the foreground — never recolour text to
`--muted-foreground` on hover. Disabled is the only state allowed to reduce contrast.

**The direction a solid fill moves on hover is decided by its default contrast, not by habit.**
`--primary` sits at 19.31:1 against white text, so it can lighten and still clear the floor by a wide
margin — `color-mix(in oklab, var(--primary) 90%, transparent)` is what the source ships.
`--accent-strong` sits at 4.88:1, barely above the floor, so lightening it would drop white text
below AA; it darkens instead — `color-mix(in oklab, var(--accent-strong) 88%, var(--brand-navy))`.
`--destructive` follows the same rule for the same reason. Derive these with `color-mix`; never
hand-pick a hover hex, because a hand-picked value hides which direction it moved and why.

`prefers-reduced-motion` swaps loops for the static compact symbol plus state text; no control
disappears. `prefers-reduced-transparency` drops `backdrop-filter` on the glass bars and falls back
to an opaque `--secondary` surface with a `--border` edge. Every loading state is exposed to
assistive technology through a live region.

### Accessibility floor

WCAG 2.2 AA on every surface, with **one accepted, scoped deviation**: at 40% glass with the inactive
stroke at 60%, the dimmed mobile-nav icon reaches 2.59:1 over dark media in the light theme and
2.46:1 over light media in the dark theme, below the 3:1 floor of SC 1.4.11. The Product Owner
evaluated it with the blur applied and accepted it. Record it as a known scoped exception, not a bug.
Three one-parameter remedies are verified if an external requirement ever forces conformance:
inactive stroke at 76% (3.01:1), glass at 53% (3.02:1), or a solid ink layer under the glass.

## Voice & Brand

Creatista speaks like someone from the Cariri who understands business: direct, without
infantilising, without startup jargon. **It never promises what it cannot prove** — that is the rule
that settles any copy dispute. Product copy ships in Brazilian Portuguese.

| Do | Don't |
|---|---|
| "Encontre quem filma, fotografa e aparece por perto" | "Conecte-se com os melhores talentos da sua região! 🚀" |
| "12 profissionais em até 25 km" | "Muitos profissionais disponíveis" |
| "Informado pelo perfil" | "Perfil verificado" |
| "A Creatista não confirmou o vínculo jurídico deste usuário" | "Usuário confiável" |
| "R$ 39,90/mês, travado até 06/09/2026" | "Aproveite sua condição especial!" |
| "Seu acesso terminou. Suas conversas continuam aqui." | "Assine agora para não perder tudo!" |
| "Você e Iarley confirmaram a conclusão" | "Trabalho finalizado com sucesso ✓" |
| "Nenhum profissional em 5 km. Tente 10 km." | "Ops! Nada por aqui 😢" |
| "Enviando — parte 3 de 7" | "Quase lá..." |
| "Perfil excluído" | "Usuário desconhecido" |

Numbers always in Brazilian format: `R$ 79,90`, `25 km`, `06/09/2026`, `14h30`. Terminology is fixed
across navigation — a module keeps one name everywhere it is linked.

Imagery: real creators, local storefronts, work in progress, recognisable neighbourhood contexts.
Natural light, spontaneous action, authentic material. No generic stock. Navy or black overlay only
for text contrast, and it preserves the human warmth. Aspect ratio is reserved before load so nothing
jumps. Portfolio video never autoplays with sound.

## Anti-patterns

Hard prohibitions, each one traceable to a decision in the source project.

- **Body text on `--accent` `#f81868`.** That token does not receive text; use `--accent-strong`.
- **Magenta for error, alert or destructive action.** Magenta means connection, selection and brand
  movement. Danger has its own red token.
- **Surface gradients or a third brand colour.** Richness comes from photography and geometry.
- **Shadow as a default separator or as decoration.** Border first, always.
- **Retyping the wordmark** in Manrope or any other face.
- **A generic "verified business" seal**, or merging trust labels into one score. The entire trust
  architecture exists in order not to make that claim.
- **Exact distance, a pinned map, or an invented distance for a manual-city profile.** Coordinates
  are discarded before persistence; a map would suggest a precision the product does not have.
- **Colour as the only differentiator of a state.**
- **A secondary action nested inside the professional card.** One card, one destination.
- **A filename on any media surface.** Thumbnail plus state badge.
- **Infinite scroll in the catalogue.** Cursor pagination with a deterministic six-hour permutation
  per business profile; stable order matters more than fluidity.
- **A compatibility score or automatic matching.** Explicit non-goal — Creatista shows who is nearby
  and the business decides.
- **Gamified reputation** — no streaks, no level badges, no celebration. Mutual completion is a
  record, not an achievement.
- **Group chat or a shared calendar.** Each hire is one conversation and one bilateral agreement.
- **Uniform radius across the whole hierarchy**, or an inner radius larger than its container's.
- **Customising `Dialog`, `Sheet`, `Popover`, `Tabs` or `Toast`** — those come from shadcn as-is.
- **A type-role class inside a choice control** (`.selectable`, `.chip`) — its `margin-bottom`
  collides with the container gap and overlaps the labels.
- **A second solid button for the same action in one viewport**, and reversing the
  secondary-then-primary order of form actions.

## Agent quick reference

- Primary action: `#080830` with `#ffffff` text.
- Connection action: `#e00055` with white text.
- Decorative accent, no text: `#f81868`.
- Link and focus: `#0060ff` light · `#8db5ff` dark.
- Page background: `#ffffff` light · `#000000` dark. Elevated surface: `#f4f5f8` · `#151522`.
- Soft text: `#6e7085` · `#c7cad6`. Border: `#c7cad6` · `#3d3d52`.

Iteration order: lock the neutral base before touching accent → count the magenta on screen and cut
it if it passes ~10% of the composition → tune type as display scale, then body legibility, then
micro-labels → match radius per component class, never one value for everything → check every
text/background pair against WCAG 2.2 AA before accepting a new colour → confirm no state depends on
colour alone.

Example briefs this system answers well: *"Generate Creatista's Discover — a 3-column grid of bleed
`4 / 5` cards with portfolio media filling the card, a distance-band badge floating at the top and a
navy scrim at the base with a 32px avatar, name and city in white. No button inside the card. Topbar
with the profile switcher and a `pioneer_beta` banner showing the beta price and the date the lock
ends."* · *"Generate the conversation with the identity notice blocking the message field, and a
contact disclosure as its own thread item."* · *"Generate the `/ops` console with a persistent
sidebar, a report queue, and mandatory reason capture before any action."*
