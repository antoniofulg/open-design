# Creatista Design System

A reusable OpenDesign design-system package extracted from the project **Creatista — Single-role
Freemium Marketplace** (`creatista-single-role-freemium-marketplace`).

> Neutral surfaces, navy structure, magenta connection, blue interaction. Manrope over shadcn/ui.

Start with [`DESIGN.md`](DESIGN.md) for the rules, [`colors_and_type.css`](colors_and_type.css) for
the tokens, and [`preview/colors-brand-core.html`](preview/colors-brand-core.html) for the first
thing worth looking at.

## Product Overview

Creatista is a responsive Brazilian marketplace platform that connects local businesses with creative
professionals — photographers, videographers, editors, models — inside a single region. It provides
three surfaces from one web application: a public acquisition site, an authenticated marketplace, and
a restricted operations console at `/ops`. The authenticated product supports profile onboarding for
both sides, a discovery catalogue with radius and multi-axis filters, durable one-to-one
conversations that carry contact disclosures and proposals in the same evidence thread, an immutable
bilateral agreement chain with independent completion declarations, portfolio media with a full
upload lifecycle, and subscription-gated access with market-state pricing.

The audience decides the design: a shop owner opening the product on a phone, standing at the
counter, between two customers, on mediocre 4G. **Mobile at 390px is the primary design viewport** —
every surface is drawn there first and expanded outward, never squeezed inward. Two product
principles carry visual weight throughout: the acting profile is always explicit and permanent, and
the interface only asserts what the platform has actually proved, which is why there is no generic
"verified" seal anywhere in the system.

## Source Context

This package was generated in place from the copied source project. Nothing here is invented; every
token, rule and component description traces to a file in this workspace.

- [`context/source-context.md`](context/source-context.md) — the generation contract and the full
  manifest of copied files.
- [`context/provenance.md`](context/provenance.md) — what was read, what was preserved where, and
  which gaps in the source evidence could not be filled.
- `docs/design/DESIGN.md` — the canonical visual spine of the source product (frontmatter carries the
  colour, typography, radius, spacing, elevation, motion and component token maps).
- `docs/design/EXPERIENCE.md` — behaviour, information architecture, voice, state patterns and the
  explicitly rejected patterns.
- `docs/design/mockups/` — 38 shipped mockups plus 17 numbered design-round reports, the correction
  rounds that produced most of the hard rules in `DESIGN.md`.
- `_specs/features/single-role-freemium-marketplace/` — product spec, UI/UX change map and the
  designer handoff.

No GitHub repository or external local folder was linked to this project, so there are no
`context/github/` or `context/local-code/` evidence notes; the copied project files *are* the
evidence.

## Package Contents

| Path | What it is |
|---|---|
| [`DESIGN.md`](DESIGN.md) | Canonical rules: product context, colour, typography, spacing, layout, radius, elevation, components, motion, voice, anti-patterns, agent quick reference. |
| [`colors_and_type.css`](colors_and_type.css) | The reusable token layer — brand primitives, both themes, type roles, radius, spacing, elevation and motion. Load this first in any new artifact. |
| [`SKILL.md`](SKILL.md) | Agent-facing usage instructions for generating new artifacts in this system. |
| [`tokens.css`](tokens.css) | The source project's own generated colour layer, preserved unmodified as the upstream reference. |
| [`fonts/manrope.css`](fonts/manrope.css) | The preserved font binding. Manrope in four static weights; no binaries exist in the source evidence. |
| [`assets/`](assets/) | Preserved brand assets: six transparent logo vectors, the portfolio hero photograph, and the reference/evidence captures reviewed during onboarding and correction rounds. |
| [`source_examples/`](source_examples/) | High-signal source code preserved unmodified — the 35 KB component vocabulary, seven per-round stylesheets, three behaviour scripts, five whole shipped screens, and the logo imports those screens reference. |
| [`preview/`](preview/) | Nine focused review cards, one concern each. |
| [`ui_kits/app/`](ui_kits/app/) | The applied interface kit: an interactive entry surface plus five modular component files. |

**`build/` is deliberately absent.** The source evidence contains no runtime icon set — no app icon,
installer icon or tray icon anywhere — so there is nothing source-backed to preserve there. Inventing
one would have been worse than the gap. The same honesty applies to `fonts/`: no font binaries exist
in the evidence, so the directory holds the preserved declaration rather than a re-encoded payload.

## Preview Manifest

Nine focused cards. Each one is a complete standalone document with its styles inlined, so it renders
correctly regardless of whether the host resolves sibling files.

| Card | What it reviews |
|---|---|
| [`preview/colors-brand-core.html`](preview/colors-brand-core.html) | Brand primitives, the neutral ramp, why there are two magentas, and the light/dark theme role table with measured contrast. |
| [`preview/colors-semantic-states.html`](preview/colors-semantic-states.html) | The four status semantics in both themes, media state badges, and every interaction state verified as a foreground/background pair. |
| [`preview/typography-specimens.html`](preview/typography-specimens.html) | The eight Manrope roles at size, the four loaded weights, the role-owned vertical rhythm, and tabular numerals. |
| [`preview/spacing-tokens.html`](preview/spacing-tokens.html) | The base-4 scale, the three-stage responsive grid, and spacing measured on two real source components. |
| [`preview/radius-and-elevation.html`](preview/radius-and-elevation.html) | The radius scale, the concentric and computed-radius rules, the three shadows, and the floating glass bars. |
| [`preview/components-buttons-and-forms.html`](preview/components-buttons-and-forms.html) | Button variants, the canonical action order, field anatomy with validation, and the filter chip row. |
| [`preview/components-marketplace-surfaces.html`](preview/components-marketplace-surfaces.html) | The professional card and its two fallbacks, trust labels, the conversation thread, and the agreement version chain. |
| [`preview/brand-assets.html`](preview/brand-assets.html) | All six preserved logo vectors on light, dark and tinted plates, plus imagery and review captures, with usage rules. |
| [`preview/applied-surfaces.html`](preview/applied-surfaces.html) | The tokens composed into Discover and the `/ops` console, plus embedded and linked preserved screens. |

## Review Workflow

Inspect in this order — it is the order a reviewer needs to make a judgement, not the order the files
were written.

1. **Open [`preview/colors-brand-core.html`](preview/colors-brand-core.html) first.** Everything else
   in the system hangs off the 70 / 20 / 10 ratio and the two-magenta split.
2. **Then [`preview/applied-surfaces.html`](preview/applied-surfaces.html)** to see the tokens under
   load, and follow its embeds into the preserved screens in `source_examples/screens/`.
3. **Then [`ui_kits/app/index.html`](ui_kits/app/index.html)** for the live version — the
   destinations and the radius chips actually work, and the identity notice actually blocks the
   composer.
4. Read [`DESIGN.md`](DESIGN.md) before changing any value. Its Anti-patterns section is the fastest
   way to tell whether a proposed change is a preference or a violation.
5. To reuse the system in a new artifact: copy [`colors_and_type.css`](colors_and_type.css) and
   `fonts/manrope.css`, link the first, then copy the component files you need out of
   `ui_kits/app/components/`. [`SKILL.md`](SKILL.md) is the agent-facing version of the same
   instruction.
6. Preserved brand files live in `assets/` and preserved implementation code in `source_examples/`.
   Use those originals rather than redrawing anything.

## Verification

Run the package audit from the project root:

```bash
"$OD_NODE_BIN" "$OD_BIN" tools connectors design-system-package-audit --path . --fail-on-warnings
```
