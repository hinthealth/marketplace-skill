# Hint Brand & UI Foundations (shared fragment)

How to build an embedded surface that looks and behaves like Hint. This file is the
foundations — tokens, shape, spacing, color, type, elevation, motion, icons, voice.
Per-component rules live in [`ui-components.md`](./ui-components.md). The Node.js reference
renderers in [`node-template.md`](./node-template.md) already use these; port the same
values to other stacks.

> **Source of truth.** These rules are Hint's design system, reproduced here so an agent can
> build a surface without a fetch. Hint's published doc at
> <https://developers.hint.com/docs/design-system> covers colors and the type scale only and
> is older than the values below — where the two disagree, this file is current. Hint is
> preparing a hosted stylesheet and public component guides; once those ship, a partner links
> the stylesheet instead of pasting tokens, and this file becomes a pointer to the guides.

> **Two distinct icon assets — don't conflate.** The marketplace listing icon (`product.icon` / `icon_url`) is a filled brand mark for the listing tile. The Core Page sidebar icon (`surface.core_page_icon` / `core_page_icon_url`) is an outlined Material-Symbols-style glyph for the practice's left nav. Different aesthetic, different field, different consumer. Reusing the listing icon for the sidebar leaves a saturated brand block fighting Hint's nav. Sidebar specifics live in [`sidebar-icons.md`](./sidebar-icons.md); the official guideline is at <https://developers.hint.com/docs/partner-asset-guidelines>.

## Principles

Five rules. When a component rule seems to conflict with one of these, the principle wins.

- **Shape signals intent.** Pill means action. Square (4px) means value or input. Rounded (8px) means surface. Don't mix them.
- **Hierarchy from size, not weight.** Headings stay at weight 400. Reach for size and line-height before reaching for bold.
- **Tokens before values.** No raw hex, px or shadow strings scattered through component code. Define the tokens once, then reference them.
- **Enabled by default.** Keep the committed action pressable and validate on submit. Disable only when the action is genuinely unavailable in this state — never because a form is incomplete. A dead button can't say what's wrong, so on a failed submit, scroll to and focus the first error and state each one inline. When you do disable, state the requirement on screen next to the action.
- **Don't invent rules.** Where this file and `ui-components.md` are silent, Hint's design system has no agreed rule yet. Pick something consistent, keep it consistent across the whole app, and say in your summary that you chose it — don't present it as Hint's.

## Your surface's design context

A marketplace app renders inside Hint's own chrome, so the app supplies the content surface
and never the page shell, nav or header. Which Hint portal hosts the surface sets the page
background and the content density:

| Surface | Hosted in | Page background | Card padding |
|---|---|---|---|
| `core_page`, `settings` | Provider portal | `--color-bg-blue` `#F6F9FD` | 16px / 20px |
| `clinical_interaction`, `clinical_chart` | Clinical portal | `--color-bg-surface` `#EFF5FD` | 12px / 16px |

Clinical surfaces are denser on purpose — a clinician reads a chart for hours and every row
of padding costs chart real estate. Everything else in this file is identical across surfaces.

## Tokens

Paste this into the app's stylesheet and reference the variables everywhere else. Hint will
host this as a linkable stylesheet; until then it's a copy, so keep it in one file rather
than spreading the values through component CSS.

```css
:root {
  /* ───── Surfaces ───── */
  --color-bg-default:   #FFFFFF;   /* cards, and any nav/header/footer the app draws */
  --color-bg-blue:      #F6F9FD;   /* page bg on core_page / settings */
  --color-bg-surface:   #EFF5FD;   /* page bg on clinical surfaces; secondary panel */
  --color-bg-muted:     #E5E8ED;   /* neutral badge fill, inline code */
  --color-bg-accent:    #EDF0FA;   /* AI / assistant surfaces */

  /* ───── Text ───── */
  --color-text-primary:    #1D2334;
  --color-text-secondary:  #43739E;
  --color-text-disabled:   #6F758B;
  --color-text-on-primary: #FFFFFF;
  --color-text-link:       #0E68E2;

  /* ───── Action / control ───── */
  --color-action-primary:        #0E68E2;
  --color-action-primary-hover:  #0D5FCF;  /* -8%  */
  --color-action-primary-active: #0C58BE;  /* -12% */
  --color-action-secondary:      #E9F1FD;
  --color-action-disabled:       #E5E8ED;
  --color-action-neutral:        #364153;

  /* ───── Borders / dividers ───── */
  --color-border-subtle:  #E6ECF4;  /* dividers, card outlines */
  --color-border-medium:  #C2C7CF;  /* structural boundaries */
  --color-field-outline:  #C4DCF8;  /* inputs, selects, outline buttons */

  /* ───── Status (muted clinical palette) ───── */
  --color-status-success-text: #00602D;
  --color-status-success-bg:   #DCFCE7;
  --color-status-error-text:   #CD0211;
  --color-status-error-bg:     #FFE2E2;
  --color-status-warning-text: #973C00;
  --color-status-warning-bg:   #FEF3C6;

  /* ───── Shadows ───── */
  --shadow-card:   0 1px 2px rgba(55,64,88,0.07), 0 2px 8px rgba(55,64,88,0.10);
  --shadow-hover:  0 4px 12px rgba(55,64,88,0.12), 0 2px 4px rgba(55,64,88,0.07);
  --shadow-modal:  0 16px 32px rgba(55,64,88,0.18), 0 4px 8px rgba(55,64,88,0.10);
  --shadow-dialog: 0 24px 48px rgba(55,64,88,0.22), 0 6px 12px rgba(55,64,88,0.10);

  /* ───── Radii ───── */
  --radius-sm:   4px;     /* inputs, chips, badges, selects */
  --radius-lg:   8px;     /* cards, panels, modals */
  --radius-pill: 9999px;  /* buttons */

  /* ───── Spacing (4px grid) ───── */
  --space-1: 4px;   --space-2: 8px;   --space-3: 12px;  --space-4: 16px;
  --space-5: 20px;  --space-6: 24px;  --space-8: 32px;  --space-10: 40px;
  --space-12: 48px; --space-16: 64px;

  /* ───── Type ───── */
  --font-sans: "Wix Madefor Text", system-ui, -apple-system, BlinkMacSystemFont,
               "Segoe UI", Roboto, sans-serif;
}
```

## Font

Wix Madefor Text, weights 400 / 500 / 700. **Not 600** — the design system does not use it,
and a stray `font-weight: 600` is the most common way a surface stops looking like Hint.

```html
<link href="https://fonts.googleapis.com/css2?family=Wix+Madefor+Text:wght@400;500;700&display=swap" rel="stylesheet">
```

```css
font-family: var(--font-sans);
```

## Shape & radii

Shape signals intent. Radii are multiples of 4 — in practice 4 and 8, and nothing else.

- **Three radii exist: 4px, 8px, and pill.** If you are reaching for a fourth, the answer is one of these three.
- **Buttons — pill.** Heights are small 24px, medium 32px, large 36px. No other heights.
- **Inputs, selects, chips, badges — 4px.** A value or an input, not an action.
- **Cards, panels, modals — 8px.**
- `2px`, `6px`, `10px`, `12px` and `16px` are **not** radii in this system. Don't use them.
- Don't mix radii inside one cluster. A 4px chip inside an 8px card is fine; two different card radii side by side is not.

A pill button beside a 4px input is correct and is what Hint looks like. If the surface reads
as "everything is 8px rounded", the shape system has been flattened and the surface will not
match the portal around it.

## Spacing

A 4px grid: 4 / 8 / 12 / 16 / 20 / 24 / 32 / 40 / 48 / 64. No 6, no 14, no 18 — never insert
intermediate values.

- Card internal padding: see the surface table above.
- Stack gap inside a card: 12px between rows of like content, 20px between sections.
- Gap between a field's label, its helper text and the field itself: 8px.

**Touch targets: 44×44px is the standard, 24×24px is the floor.** Nothing ships below 24×24;
design to 44×44 wherever the layout allows.

- The target is the interactive area, not the drawn control. A 16px checkbox and a 24px small button are correct as drawn — each sits inside its own larger pressable area.
- Never grow a component to reach 44. Button heights (24/32/36), checkbox (16) and switch (16) are locked. Extend the hit area with padding instead.
- Below 44, leave enough space that a 24px circle centred on each target doesn't touch its neighbour. Packed icon-only rows — toolbars, table row actions, overflow menus — are where this fails.
- This applies on desktop as well as mobile. Practice staff use these surfaces on tablets.

## Color

A blue-leaning neutral system. The page background is pale blue, not white — white is
reserved for cards. The result is a "panels floating on slate" feel. An app that paints its
page white reads as a foreign document pasted into Hint.

- **Name colors semantically.** `--color-blue-500` is wrong; `--color-action-primary` is right.
- `#0E68E2` is the only primary. Don't ship a second blue.
- Secondary text is blue-gray `#43739E`, never warm gray. Everything stays on the blue axis.
- Text contrast is at least WCAG AA: 4.5:1 for body text, 3:1 at 18px and up.
- **No gradients.** Flat backgrounds only.

**Surfaces.** `--color-bg-default` is the card background. `--color-bg-blue` and
`--color-bg-surface` are page backgrounds — pick by surface. `--color-bg-muted` is the
neutral badge fill. `--color-bg-accent` is reserved for AI and assistant surfaces.

**Borders — three values and no more.** `--color-border-subtle` for dividers and card
outlines. `--color-border-medium` for boundaries that define structure, or where a lighter
stroke would be too subtle. `--color-field-outline` for inputs, dropdowns, search bars and
other controls of that kind.

**Controls.** `--color-action-primary` for primary button fills, icon buttons, and the stroke
on an input's active or hover state. `--color-action-secondary` where primary would be too
strong. `--color-action-disabled` for a disabled control's background.
`--color-action-neutral` where several buttons or icons sit together — quick actions on a
table row — and primary blue would be too much on screen.

**Text.** `--color-text-primary` is default text. `--color-text-secondary` is for labels
needing a second colour for hierarchy, for secondary info, and for placeholder or selection
text — **never for text the user can click**. `--color-text-disabled` is text on a disabled
control. `--color-text-on-primary` is white text on a saturated fill.

**Clickable text is primary blue.** Anything a user clicks or taps to act — a link, a ghost or
secondary button's label, an inline action — takes `--color-text-link` (`#0E68E2`, the same
value as `--color-action-primary`). When a static label and a clickable control render the
same colour, the control has stopped reading as clickable. The one exception is the outline
button, whose label is deliberately neutral and carries its intent in the icon.

**Status.** Success, error and warning each have a text token and a background token. The text
token carries icons and text; the background token is the light fill behind them. The pairs
are pre-checked for contrast — **don't recombine text and background across pairs**, and
don't invent status colors.

**There is no info pair.** For an informational badge or callout, use `--color-bg-surface`
with `--color-text-secondary` text. Don't add an info color.

**Disabled has two tokens, and they are not interchangeable.** The control itself — a field, a
button, a select — uses `--color-action-disabled`. The text inside or beside it uses
`--color-text-disabled`. Swap the tokens; **never fake it with `opacity`**. Opacity dims the
border, the icon and the text unequally and lands outside the palette.

## Typography

Hierarchy reads from size and line-height, not boldness.

| Style | Weight / Size / Line height / Tracking | Use for |
|-------|----------------------------------------|---------|
| `heading-md` | 400 / 24px / 32px / - | The surface's top-level title |
| `heading-sm` | 400 / 18px / 24px / - | Section headers, card headers |
| `title-md-bold` | 700 / 16px / 24px / 0.15px | Card titles, modal titles, list headers, active or selected states |
| `title-md` | 400 / 16px / 24px / 0.15px | Inactive nav items, unselected tabs, short labels beside icons |
| `title-sm` | 500 / 14px / 20px / 0.1px | Active tab labels, switcher labels |
| `label-md` | 500 / 14px / 16px / 0px | Form labels, button labels, group headers |
| `body-md` | 400 / 14px / 20px / 0.25px | Body text, descriptions, checkbox and radio labels |
| `body-sm` | 400 / 12px / 16px / 0.4px | Timestamps, metadata, inline help |
| `label-sm` | 500 / 11px / 16px / 0.5px | Eyebrows and table column headers |

- **All headings are weight 400.** If a heading needs emphasis, go up a size, not bolder.
- `title-md-bold` (16/24/700) is the workhorse for card titles, modal titles, list headers, and active or selected states. It is the bold style — reach for it instead of bolding something else.
- **`label-sm` is never uppercase.** Don't set `text-transform` on it.
- Body copy carries +0.25px tracking. It gives dense UI just enough air — don't override it per component.
- Don't skip the tracking values. At 11-16px they are what keeps dense labels legible.
- **Minimum readable size is 11px. Anything smaller is a bug.** 13px and 15px are not on the scale either.
- `heading-md` (24/32) is the top of the scale for an embedded surface. Larger heading styles exist in Hint's legacy library and nothing new should reach for them — the one exception is a metric value, below.

## Elevation

Five tiers, and never two shadows on one surface.

1. **Outline only**, no shadow — inline panels, table wrappers, list rows, the main content container.
2. **`--shadow-card`** — the default for any primary content card.
3. **`--shadow-hover`** — card on hover, and dropdown menus.
4. **`--shadow-modal`** — modal-lite panels and popovers above overlays.
5. **`--shadow-dialog`** plus a scrim — true modals.

A table or an inline panel takes tier 1. Putting `--shadow-card` on a table wrapper is the
most common elevation mistake.

## Motion

300ms on everything, standard ease. Four sanctioned uses — that is the whole system.

- Dropdown open/close, modal fade, skeleton shimmer, progress fill. **Nothing else animates.**
- Hover on a filled control darkens 8%; active/pressed darkens 12%. The primary blue's values are in the token block — don't recompute them per component.
- No bounce. No spring. No transform-scale on press.
- Respect `prefers-reduced-motion` and drop to no transition.

## Icons

This section covers the icons **inside** your app's own UI — buttons, rows, toolbars, empty
states. It does not cover the `core_page` sidebar icon, which is a separate asset in the
practice's left nav and is always **Material Symbols Outlined** at weight 400, because that
is what Hint's own nav uses: see [`sidebar-icons.md`](./sidebar-icons.md) for that one.

Outline icons at 24×24 on a 2px stroke with rounded caps, inheriting `currentColor`.
**Material Symbols Rounded** is the sanctioned source for in-app icons — it matches the
house style and needs no asset handoff.

- Sizes: 16 for dense rows, 20 for common use, 24 for nav and toolbars.
- **No emoji. No Unicode glyphs as icons. No icon fonts in product code** — inline the SVG or ship the file.
- Strip `width`, `height` and `fill` off a downloaded glyph and let it inherit `currentColor` and its container's size.
- An icon never carries meaning alone. An icon-only control needs a tooltip and an accessible name.

## Voice & copy

- **Direct, clinical, calm.** No hype, no exclamations. This is software used by front-desk staff and clinicians during a workday.
- **Second person.** Address the user as "you".
- **Title case for buttons, headers, field labels, and tab or segment labels.** Headers means page titles, section headers, card and modal titles, and table column headers. "Save Changes", "Patient Details", "Date of Birth".
- **The only exception is copy that is a literal full sentence, which takes sentence case.** "I agree to the terms of service", not "I Agree to the Terms of Service".
- **Sentence case for running text** — helper text, empty-state messages, errors and tooltips.
- Acronyms (EMR, DPC, API) stay uppercase.
- **Nouns for nav, verbs for actions.** Nav: Patients, Invoices, Memberships. Actions: Add Patient, Send Message, Charge Card.
- Use the real label, not a cute one. "Invoice" not "Bill". "Member" not "Patron". Match the words Hint already uses for the same object, so the app doesn't rename things the user knows.
- Empty states name the object, then the action. "No invoices yet" plus a single primary action.
- Error text is literal and fixable. "Card declined — try a different card" beats "Something went wrong".
- Dates `MMM D, YYYY`. Times in the user's timezone, `h:mm a`. Money in USD as `$1,234.56`, negatives with a leading `-$` in `--color-status-error-text`.
- **No emoji. No marketing adjectives** — seamless, powerful, delightful.

## Responsive baseline — ship with every app, regardless of surface

**Marketplace apps are routinely opened on tablets and phones inside the practice mobile experience.** A desktop-only layout — fixed multi-column grids, padding tuned for ≥800 px viewports, rows with right-aligned chips — breaks visibly on iPhone-class viewports (393 px wide) the first time it ships. Building responsive from v1 avoids the retroactive patching cycle.

Two breakpoints cover ~all real cases:

- `max-width: 720px` — tablet
- `max-width: 480px` — phone

```css
/* Base — desktop default */
body { padding: var(--space-6); background: var(--color-bg-blue); }
h1 { font-size: 24px; line-height: 32px; font-weight: 400; }   /* heading-md */
.kpi-value { font-size: 36px; line-height: 44px; font-weight: 400; }
.kpis, .cards, .dashboard-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: var(--space-4); }

@media (max-width: 720px) {
  body { padding: var(--space-3); }
  h1 { font-size: 18px; line-height: 24px; }                   /* heading-sm */
  .kpi-value { font-size: 28px; line-height: 36px; }
  /* Any multi-column grid collapses to a single column */
  .kpis, .cards, .dashboard-grid { grid-template-columns: 1fr; }
  /* Rows with right-aligned secondary content (chips, meta) restructure into a 2-row layout
     so the secondary content can wrap below the primary instead of cramming into a narrow column. */
  .worklist-row { display: block; }
  .worklist-row .row-meta { display: flex; flex-wrap: wrap; gap: var(--space-2); margin-top: var(--space-1); }
}

@media (max-width: 480px) {
  body { padding: var(--space-2); }
  .kpi-value { font-size: 24px; line-height: 32px; }
}
```

> **One deliberate departure.** `.kpi-value` sits outside the type scale: the design system
> tops out at `heading-md` (24px) for an embedded surface and defines no metric-value style,
> but a KPI number has to read at a glance from across a desk. The three sizes above are the
> metrics of Hint's larger legacy heading styles, so the departure stays inside the system's
> own numbers rather than inventing new ones. Replace them if Hint publishes a dashboard
> style; until then, don't "correct" them down to `heading-md`.

The `<meta name="viewport" content="width=device-width, initial-scale=1">` tag in the HTML head is essential — without it iOS Safari scales the page like a desktop site and the breakpoints never fire. The template includes it; don't drop it.

## Empty-state copy patterns

Real marketplace apps hit several "no data yet" states routinely:

| State | When | Recommended copy |
|---|---|---|
| No active members | Fresh practice, no memberships yet | "No active members yet. New patients you enroll in Hint will appear here." |
| No `<resource>` data yet | Membership exists, but no labs / charges / interactions of the relevant type | "No labs on file yet for this panel. They'll appear here as they're imported from the EMR." |
| Sandbox-only context | The user is in a sandbox practice with no seed data | "This is a sandbox practice. Install **Sandbox Studio** from the Hint marketplace to seed realistic test data." |
| Backend unavailable | API or DB error during render | "Couldn't load <resource> right now. Refresh in a moment, or contact your practice admin if this persists." |

Ship these states from v1 — every fresh install hits at least one of them, and a blank screen reads as broken even when the app is working correctly. The recommended pattern is a centered card with a one-line headline and a brief follow-up sentence; no spinner unless an action is pending.
