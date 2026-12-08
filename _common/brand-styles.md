# Hint Brand & UI Styles (shared fragment)

Tokens for embedded surfaces so the partner's app feels native inside the Hint portal. The Node.js reference renderers in [`node-template.md`](./node-template.md) already use these — port the same values to other stacks.

> **Source of truth.** Hint's published design system — <https://developers.hint.com/docs/design-system> — defines the colors and the type scale, including the canonical token names used below. The values in this file are a convenience copy so an agent can build a surface without a fetch. If the two ever disagree, the published doc wins; re-read it before changing any color or type value here.

> **Two distinct icon assets — don't conflate.** The marketplace listing icon (`product.icon` / `icon_url`) is a filled brand mark for the listing tile. The Core Page sidebar icon (`surface.core_page_icon` / `core_page_icon_url`) is an outlined Material-Symbols-style glyph for the practice's left nav. Different aesthetic, different field, different consumer. Reusing the listing icon for the sidebar leaves a saturated brand block fighting Hint's nav. Sidebar specifics live in [`sidebar-icons.md`](./sidebar-icons.md); the official guideline is at <https://developers.hint.com/docs/partner-asset-guidelines>.

## Font

```css
font-family: "Wix Madefor Text", system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
```

Load via Google Fonts:

```html
<link href="https://fonts.googleapis.com/css2?family=Wix+Madefor+Text:wght@400;500;700&display=swap" rel="stylesheet">
```

## Colors

Token names are the design system's own — use them when naming CSS variables so drift stays easy to spot.

| Token | Hex | Use for |
|-------|-----|---------|
| `color-bg-default` | `#FFFFFF` | Cards, nav, footer, page header, message windows |
| `color-bg-surface` | `#EFF5FD` | Table headers, active item background in a sub-menu |
| `color-action-primary` | `#0E68E2` | Primary button background, icon buttons, active/hover stroke on an input |
| `color-action-secondary` | `#E9F1FD` | Secondary controls, where primary would be too strong |
| `color-action-disabled` | `#E5E8ED` | Disabled control background |
| `color-text-primary` | `#1D2334` | Default body text |
| `color-text-secondary` | `#43739E` | Labels, secondary info, placeholder text, selection |
| `color-text-disabled` | `#8A90A5` | Text in a disabled control |
| `color-text-on-primary` | `#FFFFFF` | Text on a primary blue button |
| `color-text-link` | `#0E68E2` | Text links |
| `color-border-subtle` | `#E6ECF4` | Table rows, container outlines, visual grouping, low-priority components |
| `color-border-default` | `#C2C7CF` | Clear separation from the background, where a lighter stroke is too subtle |
| `field-outline` | `#C4DCF8` | Input, dropdown and similar component outlines — the resting state, not the focus state |
| `color-status-success-text` | `#00602D` | Success icons and text |
| `color-status-success-bg` | `#DCFCE7` | Success toasts and status chips |
| `color-status-error-text` | `#CD0211` | Error icons and red text |
| `color-status-error-bg` | `#FFE2E2` | Critical alerts, status chips, occasionally a destructive action button |
| `color-status-warning-text` | `#973C00` | Warning icons and text |
| `color-status-warning-bg` | `#FEF3C6` | Warning alerts and status chips |

**Control states** — derive these from the control color rather than hardcoding a second blue:

* Hover - 8% darker than the control color (`#0E68E2` becomes `#0D60D0`).
* Active / pressed - 12% darker than the control color (`#0E68E2` becomes `#0C5CC7`).

The design system defines no `info` status color. Don't invent one — use `color-action-secondary` as the fill with `color-text-link` as the text for informational callouts.

## Typography scale

| Style | Weight / Size / Line height / Tracking | Use for |
|-------|----------------------------------------|---------|
| `heading-md` | 400 / 24px / 32px / - | Page titles |
| `heading-sm` | 400 / 18px / 24px / - | Section headers, card headers |
| `title-md-bold` | 700 / 16px / 24px / 0.15px | Modal titles, list headers, active nav and tab items |
| `title-md` | 400 / 16px / 24px / 0.15px | Inactive nav items, unselected tabs, short labels beside icons |
| `title-sm` | 500 / 14px / 20px / 0.1px | Column headers, button text |
| `label-md` | 500 / 14px / 16px / 0px | Form labels, table headers |
| `body-md` | 400 / 14px / 20px / 0.25px | Body text, descriptions |
| `body-sm` | 400 / 12px / 16px / 0px | Timestamps, metadata, inline help |
| `label-sm` | 500 / 11px / 16px / 0.5px | Captions and secondary labels in data-dense areas |

Don't skip the tracking values — at 11-16px they are what keeps dense labels legible. The design system states these sizes in points; use the pixel values above on the web.

`label-sm` is **not** uppercase. Set `text-transform` only where a specific design calls for it.

## Components

```css
.btn-primary {
  background: #0E68E2;
  color: #FFFFFF;
  border: none;
  border-radius: 8px;
  padding: 8px 16px;
  font-family: inherit;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
}
.btn-primary:hover { background: #0D60D0; }
.btn-primary:active { background: #0C5CC7; }
.btn-primary:disabled { background: #E5E8ED; color: #8A90A5; cursor: default; }

.btn-secondary {
  background: #E9F1FD;
  color: #0E68E2;
  border: none;
  border-radius: 8px;
  padding: 8px 16px;
  font-family: inherit;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
}
.btn-secondary:disabled { background: #E5E8ED; color: #8A90A5; cursor: default; }

.card {
  background: #FFFFFF;
  border: 1px solid #E6ECF4;
  border-radius: 12px;
  padding: 24px;
}

input, select, textarea {
  border: 1px solid #C4DCF8;
  border-radius: 8px;
  padding: 8px 12px;
  font-family: inherit;
  font-size: 14px;
  color: #1D2334;
}
input:focus { outline: none; border-color: #0E68E2; box-shadow: 0 0 0 3px rgba(14, 104, 226, 0.25); }
```

`field-outline` (`#C4DCF8`) is the resting outline; `color-action-primary` (`#0E68E2`) is the active/hover stroke. Don't swap them.

**On radii:** the published design system does not define radius or spacing tokens. The values above — 8px on controls (buttons, inputs, selects), 12px on cards — are this skill's convention so that every generated surface matches the others. Keep them consistent across the whole app, and prefer them over a framework default.

## Responsive baseline — ship with every app, regardless of surface

**Marketplace apps are routinely opened on tablets and phones inside the practice mobile experience.** A desktop-only layout — fixed multi-column grids, padding tuned for ≥800 px viewports, rows with right-aligned chips — breaks visibly on iPhone-class viewports (393 px wide) the first time it ships. Building responsive from v1 avoids the retroactive patching cycle.

Two breakpoints cover ~all real cases:

- `max-width: 720px` — tablet
- `max-width: 480px` — phone

```css
/* Base — desktop default */
body { padding: 24px; }
h1 { font-size: 28px; }
.kpi-value { font-size: 36px; }
.kpis, .cards, .dashboard-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }

@media (max-width: 720px) {
  body { padding: 12px; }
  h1 { font-size: 22px; }
  .kpi-value { font-size: 26px; }
  /* Any multi-column grid collapses to a single column */
  .kpis, .cards, .dashboard-grid { grid-template-columns: 1fr; }
  /* Rows with right-aligned secondary content (chips, meta) restructure into a 2-row layout
     so the secondary content can wrap below the primary instead of cramming into a narrow column. */
  .worklist-row { display: block; }
  .worklist-row .row-meta { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 6px; }
}

@media (max-width: 480px) {
  body { padding: 8px; }
  h1 { font-size: 20px; }
  .kpi-value { font-size: 24px; }
}
```

> **Deliberate departure.** The `h1` and `.kpi-value` sizes above sit outside the published type scale, which tops out at `heading-md` (24px) and defines no dashboard or metric-value style. They are kept on purpose so KPI numbers read at a glance. Replace them with real tokens if the design system later publishes dashboard type; until then, don't "correct" them down to `heading-md`.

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
