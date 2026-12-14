# Hint UI Components (shared fragment)

Per-component rules for an embedded surface. Foundations — tokens, shape, spacing, color,
type, elevation, motion, voice — are in [`brand-styles.md`](./brand-styles.md); read that
first, because a rule here never overrides a principle there.

## How to use this file

1. **Find the component below before building one.** Most of what a marketplace app needs is already specified.
2. **Where a component isn't listed, Hint has no agreed rule yet.** Build it, keep it consistent with the foundations, and say in your summary that you chose the rules — don't present them as Hint's.
3. **Rules marked _settled_ are final.** Build exactly to them. Everything else is the current direction and may still change; follow it, but don't extrapolate new rules from it.

**Settled:** Button, Segmented control, Text input, Phone input, Switch / Toggle, Switcher,
Tabs, Alert, Badge / status / tag.

## Picking the right component

| The user is… | Component |
|---|---|
| Committing an action | Button |
| Picking exactly one of 2-5 visible peers that changes what's on screen | Segmented control |
| Picking one value from a known set | Select |
| Choosing between two fixed modes the page then obeys | Switcher |
| Moving between peer views of the same object | Tabs |
| Turning any number of independent options on | Checkbox group |
| Picking one of a small visible set | Radio group |
| Flipping a setting that takes effect immediately | Switch |
| Reading status they need while they work | Alert |
| Seeing that something already happened | Toast |
| Reading a non-interactive state label | Badge |

If a Select would work for a choice, use a Select. Segmented controls spend width to avoid a
click, so they earn it only when the options are worth showing.

## Button
*settled*

The pill. Every committed action. Shape signals intent — pill means action.

**Five styles, no others.**

| Style | When | Fill | Label |
|---|---|---|---|
| **Primary** | The one action that moves the user forward — Submit, Save, Continue | `--color-action-primary` | `--color-text-on-primary` |
| **Secondary** | The resting default for any non-primary action; a real alternative — Back, Cancel | `--color-action-secondary` tint on a light surface, `--color-bg-default` white on a blue one | `--color-text-link` |
| **Outline** | A row of peer actions where a blue label on each would be too much | `--color-bg-default` + 1px `--color-field-outline` | `--color-text-primary`, intent in the icon |
| **Ghost** | Low priority, advanced or rarely used — never the only action on a screen | none | `--color-text-link` |
| **Link** | The action sits inline with text, as part of a sentence | none | `--color-text-link`, underline on hover |

**Four intents, no others.** Style answers priority; intent answers consequence. Decide them
separately — a destructive action can be primary, secondary or a link, and its intent doesn't
change which.

- **Blue** is every default action. Reach for another intent only when the consequence demands it — not to add emphasis, and not to break up a row.
- **Green** — the action approves or completes something. Approve Request, Mark as Paid. `--color-status-success-text` / `--color-status-success-bg`.
- **Red** — the action deletes, voids, or cannot be undone. Delete Patient, Void Invoice. If one click gets it back, it isn't destructive. `--color-status-error-text` / `--color-status-error-bg`.
- **Warning** — the action puts something on hold but is reversible. Place on Hold, Pause Billing. `--color-status-warning-text` / `--color-status-warning-bg`.

Intent colors reuse the status tokens — there are no button-specific colors.

**Geometry**

- `--radius-pill`, always.
- Three sizes and no others: small 24px, medium 32px, large 36px. The size matches how dense the surface is, not how long the label is.
- Four content shapes: text, icon + text, text + icon, icon only. A leading icon reinforces the verb; a trailing icon means disclosure.
- Icon-only buttons keep the height of their text counterpart — 24 / 32 / 36 — and become square, never smaller.
- Ghost and link buttons still occupy the full 24 / 32 / 36 hit target even though nothing is drawn around them.

**Label**

- Weight 500 in every style, intent and size — `label-md` (14/16) at all three sizes. The label does not shrink with the button; only height and horizontal padding change.
- Title case, a verb and a noun: "Save Changes", "Add Patient".
- A label never wraps or truncates. When the row gets tight, work through these in order and stop once it fits: **1** shorten the copy; **2** move non-actions (status, metadata) out of the action row; **3** make some secondary actions icon-only, only where the icon names the action by itself; **4** stack them full-width with an 8px gap, and only for a row of two or three.
- Icon-only buttons need an accessible name and a tooltip. The icon is not the label.

**States**

- Hover darkens the fill 8%; active 12%. No transform-scale on press.
- Focus: a 2px `--color-action-primary` ring. A halo is allowed on buttons.
- Disabled swaps tokens — `--color-action-disabled` fill, `--color-text-disabled` label. Never opacity.
- A disabled button is never the explanation. If it's disabled, the requirement is stated on screen next to it. A disabled button keeps its accessible name; use `aria-disabled` where the user benefits from focusing it to hear why.

**Don't**

- More than one filled button per content container. If you need two, one of them is lying. A green Approve beside a blue Save is still two primaries.
- Primary for Cancel, Back, or any secondary choice.
- Ghost as the only action on a screen — if users must click it to finish the task, it isn't low priority.
- Disable submit until the form validates. Let them press it, then show what's wrong.
- A link for anything that changes data. If clicking it writes, it's a button.
- A border on Secondary — both fills are borderless. A stroke makes it an Outline button.
- Switching Secondary's fill to signal priority. The fill follows the background, not the hierarchy.
- An icon-only primary. An icon-only button for an action the icon can't say alone. Two icon-only buttons in one row with similar icons.
- A sixth style, or a fifth intent. Destructive intent on a reversible action because it feels weighty. Warning and destructive in the same group — pick which it is.

> Does this move the user forward? → Primary. A meaningful alternative? → Secondary. Optional or advanced? → Ghost. Just navigation or reference? → Link.

## Text input
*settled*

Free-text entry. Square shape signals value, not action.

- `--radius-sm` (4px), 1px `--color-field-outline` border, **36px tall**.
- A visible label above the field, always. Never placeholder-only labelling.
- Focus ring 2px `--color-action-primary` with `outline-offset: -1px`.
- Error: `--color-status-error-text` border plus red helper text **that says how to fix it**. Color alone is never the error signal.
- On a failed submit, scroll to and focus the first field in error. Never leave the user hunting.
- Disabled: `--color-action-disabled` fill, `--color-text-disabled` text and label. Not opacity.
- Input text is `body-md`; the label is `label-md`; a required asterisk is `--color-status-error-text`.

## Search input

Narrowing what's already on screen. Input geometry, not button — 4px radius, 36px tall, leading search glyph. Don't use it for global navigation search; the portal provides that.

## Select

Pick one value from a known set. A value, not an action — square, not pill.

- `--radius-sm` (4px), 36px tall, label plus a trailing chevron.
- Use it for toolbar filters, date ranges, and any bounded single choice.
- Filters are Selects. A set that needs an "All" option is a filter, so it is a Select and not a Segmented control.
- Never style it as a primary action, and never give it pill geometry — that reads as a button.

## Number & currency input

Numeric entry with steppers. Money uses a currency field instead, formatted `$1,234.56`, with
negatives as a leading `-$` in `--color-status-error-text`.

## Date & time input

Dates display as `MMM D, YYYY`. Times render `h:mm a` in the user's timezone. Input geometry.

## Phone input
*settled*

Phone entry with a number-type selector, and the option to add more than one number.

- Collect the type. A number with no type is ambiguous downstream.
- Label `title-sm` above the field, asterisk in `--color-status-error-text`. Never a placeholder as the label.
- Input and type select are both `--radius-sm` (4px), 36px tall.
- An international-format toggle is a text link, not a button — it switches format, it doesn't submit.
- "Add another phone" is a ghost action. It's additive, so it never competes with the form's primary.

## Checkbox

Independent on/off per option.

- Box 16×16, label 8px to its right in `body-md`, `--color-text-primary`. **One size only** — there is no small or large checkbox.
- Unchecked: `--color-bg-default` fill, 1px `--color-field-outline` border.
- Checked: `--color-action-primary` fill, no border, a white 10×10 check inset 3px.
- Indeterminate: white fill, `--color-action-primary` border, an 8px dash across the middle. It reports the state of children and is **never a third value a user can select**.
- Error: border and check go `--color-status-error-text`. The box stays white even when checked.
- Disabled: `--color-action-disabled` fill, `--color-border-medium` border, check `--color-text-disabled`. **The label stays `--color-text-primary`** — only the control greys. Never opacity.
- Groups: header is `label-md`, then 8px between stacked options, 16px between options in a row.
- Use a Switch for a single option, and a Radio group where only one option can be chosen.

## Radio group

One choice from a small visible set — two to five options where seeing all of them matters.
Past five, use a Select.

- A 16px circle with a 1px ring, label 8px to its right in `body-md`.
- Unselected: `--color-bg-default` fill, `--color-field-outline` ring.
- Selected: `--color-action-primary` ring with an 8px dot of the same colour. **The fill stays white** — the dot carries the state, not a fill.
- Error: ring and dot go `--color-status-error-text`. Only a selected radio has an error state.
- Disabled: as Checkbox. The label stays primary; only the control greys.
- Groups: same header and spacing as Checkbox.

## Switch / Toggle
*settled*

A setting that takes effect immediately. Anything that needs a Save to commit is a Checkbox
in a form instead.

- Track 32×16, knob 12×12 with a 2px inset. The knob travels 2px → 18px; nothing else moves.
- 300ms ease. No bounce, no spring.
- **Off is `--color-action-neutral`, not grey.** Grey track means disabled, so an off toggle that reads grey is wrong.
- The glyph sits opposite the knob — cross when off, check when on.
- Disabled off: `--color-action-disabled` track, white knob. Disabled on: the blue track stays at full strength and the knob and check go to `--color-action-disabled`.
- Label is `label-md`, 8px from the track.

## Field label & helper text

The label above a field, its required marker, and helper text directly under the label.

- Label → helper text → field → error text. Helper text is **never** inside the field as a placeholder, and never inside an upload card or dropzone. The interior of a dropzone is for its own instruction ("Drag an image here, or browse").
- Validation and error text sit **below** the field. Guidance above, correction below — users read guidance before acting, and on mobile anything below the field is covered by the keyboard.
- In a label-beside layout, helper text goes in the label column under the label, matching its alignment, never under or beside the control.
- Gap between label, helper text and field is 8px.
- More than one line of helper text runs purpose first, requirements second: "400×400 px or larger. JPG, PNG."

**Inline helper text or a tooltip?**

- **Inline if it affects the input** — anything that changes whether or what the user enters or uploads.
- **Inline if it affects trust** — who sees the data, where it appears, privacy or consent context. Never behind a tooltip; it reads as buried.
- **Tooltip only for once-only reference** — accepted formats, edge-case detail a returning user won't need again. The trigger sits beside the label, never inside the field.
- On mobile, prefer inline. The tooltip target is small and it interrupts the form flow.

## Card

The default surface for a primary block of content.

- **8px radius**, `--shadow-card`, 1px `--color-border-subtle`.
- Padding per surface: 16/20 on `core_page` and `settings`, 12/16 on clinical surfaces.
- Stack gap inside a card: 12px between rows of like content, 20px between sections.
- **White is reserved for cards.** The page background is pale blue.
- Never two shadows on one surface, and never two different card radii side by side.

**On mobile**, a card is either floating or full-width, and the page decides which:

- **Floating** — several peers with dynamic content. Gutters left and right, an even gap between cards, page background visible, shadow kept. Cards hug their content and never stretch to fill the screen. Use for browsing lists.
- **Full-width** — one primary container doing one job. Flush to both edges, running to the bottom of the viewport, inner padding kept so content never touches the edge. Also right where there is a lot of information and little space.

## Panel

A card without elevation — the outline-only variant for table wrappers, inline panels and
list rows. Elevation tier 1: border, no shadow.

## Modal

A blocking task that must be finished or dismissed. Use it for a short task that genuinely
needs to interrupt, or to confirm something destructive — not for anything routine, because
confirmation fatigue is real.

- 8px radius, `--shadow-dialog` plus a scrim (tier 5). `--shadow-modal` is for modal-lite panels and popovers above overlays.
- 300ms fade.
- One primary button per modal. Never stack modals.
- **On mobile a modal becomes a bottom sheet**, opening at 85% of viewport height — never 100%. A sheet that needs the full screen is a page instead, and so is a form too long to fit. Close is an X in the top right; show an explicit Cancel only when the user didn't ask for the sheet. `--radius-lg` on the top two corners only, `--shadow-modal`.

## Popover & flyout menu

- **Popover** — a small anchored surface with content or controls in it. `--shadow-modal` above an overlay, otherwise `--shadow-hover`. A message with no interaction is a Tooltip, not a Popover.
- **Flyout menu** — an icon-only trigger, usually overflow dots, opening an anchored list of actions. For per-row or per-card actions in dense lists. `--shadow-hover`, items at least 44×44. Don't bury the row's most common action in it, and don't use one when there's exactly one action.

## Collapsible section & accordion

A section that opens and closes, 300ms ease. An accordion is a stack of them where the user
only needs one at a time. Never collapse the section carrying the page's main point, or
anything the user needs in order to act.

## Tabs
*settled*

Switching between peer views of the same object — same object, different lens. Tabs read as
navigation: quiet, under a title, and they scale.

- A tab item is 4px/8px of padding on a 20px line — 28px tall. **8px between items**, and the row sits on a 1px `--color-border-subtle` rule.
- Active is `title-sm` in `--color-action-primary` over a 2px underline of the same colour. Every other tab is `body-md` in `--color-text-secondary`. Weight and colour both change — the underline is not carrying it alone.
- A badge sits 4px after the label: either a 4px dot in `--color-status-error-text` for something unseen, or a 26px `--color-action-primary` pill with `label-sm` in white for a count. One or the other, never both.
- When the row runs out of width, close the gap from 8px to 0 first. **Padding never goes below 8px and labels never truncate.** Still too narrow: scroll the row horizontally, with an arrow at the end on desktop and a swipe on mobile.
- On mobile, tabs scroll horizontally. They never wrap to a second line.
- Don't use tabs as a wizard — steps aren't peers — and don't use a Segmented control for view switching.

## Segmented control
*settled*

One choice among two to five visible options, welded into a single control. Exactly one option
is on, and the group reads as one object, not a row of buttons. Use it for switching the
scope or mode of what's already on screen — Day / Week / Month, List / Grid.

- Two to five segments, exactly one active at all times. **There is no empty state.** A sixth option means a different component; past five it's a Select.
- The segments are peers — mutually exclusive, the same level, the same kind of thing. **Never a superset beside its own subsets:** "All" next to "Active" is not a choice between peers, it's a filter, and filters are Selects.
- The group owns a **single** 1px `--color-field-outline` stroke. Segments are divided by one shared stroke and the last has none. Never let two borders stack, and never give each segment its own full border — every interior seam would stroke twice.
- Only the group's outer corners are rounded, `--radius-sm`. Interior corners are 0. No gaps, no shadow between segments.
- **`--radius-sm`, not pill** — it picks a value, so it takes select geometry.
- Two sizes only: regular 36px and small 32px, padding-x 16px and 8px.
- Active segment: `--color-action-primary` fill, white label. The divider it shares with the segment before it goes to the fill color, so the active block reads as one solid edge.
- Inactive: transparent on white, `--color-text-primary` label. Hover tints it `--color-action-secondary` and leaves the label alone. Active and disabled segments have no hover.
- Labels are `body-md` at both sizes, **weight 400 in every state** — the label does not bold when a segment becomes active. One or two words, title case.
- Focus: a 2px `--color-action-primary` ring inset on the segment. No halo — it would break the shared stroke.
- Disabled swaps tokens, never opacity. No icon-only segments; icons only beside a label, and then on every segment or none.

> Is exactly one of them on? → Segmented control. Does it move you to another view? → Tabs. Are they independent actions? → Spaced buttons. More than five? → Select.

## Switcher
*settled*

A binary fork between two equal, fixed alternatives — the mode or scope someone is operating
in. It reads as a control the user sets, not a place they navigate to, and it is visually
heavier than Tabs precisely because it is a decision rather than browsing.

- A 36px tray in `--color-bg-surface` at `--radius-pill`, 4px of padding, 4px between the two options.
- Each option is 28px tall with 16px of side padding, `--radius-pill`, and a `title-sm` label.
- Active: `--color-action-primary` fill, `--color-text-on-primary` label, `--shadow-card`. Resting: no fill, `--color-action-primary` label. **The resting option is never greyed** — both halves are live.
- Exactly two options, both always visible. The pair never changes length at runtime.
- Three or more options is a Segmented control. Moving between sections of one object is Tabs. Both halves are states, never verbs — don't put an action in it.

## Multi-select chips

Several values from a set, shown as removable chips.

- The chip is 22px tall with `--radius-pill` — the one place pill geometry marks a value rather than an action.
- `--color-action-secondary` fill, `--color-text-primary` label in `label-md`, no border.
- Padding is asymmetric: 12px leading the label, 8px between label and icon, 4px trailing the icon.
- Dismiss is a 16px clear glyph in `--color-action-neutral` at the trailing edge. **It is the only target that removes a value** — the chip body is not clickable.
- Chips sit 8px apart, 12px in from the field's leading edge, caret 12px in from the trailing edge. The field is 38px tall rather than 36px so it clears the chips.
- Don't give the chips status-Badge geometry. Chips are interactive; badges never are.

## Dropdown button

One default action with a menu of variants attached — Save / Save and close / Save as draft.
The visible half is the primary action and follows the Button rules. Don't hide the only
action inside the menu, and don't use it as a value picker — that's a Select.

## Alert
*settled*

Persistent in-page status the user needs to see while they work.

- The headline names the event; the body says what to do.
- Status text token on the matching status background token. Muted palette — no neon, no gradient.
- Text is left-aligned inside the alert, even when the alert sits in a centered container.
- **No icons.** They add visual noise in dense workflows. This is the documented exception to "color is never the only signal" — the word plus the color *is* the signal.
- Never recombine a status background with another pair's text.

## Toast

Transient confirmation of something that already happened. Never put anything the user must
act on in a toast — it disappears.

## Badge / status / tag
*settled*

The one component for every tag, badge and status indicator. Don't build a variant.

- Status palette plus `label-sm` (11/16/500, +0.5px tracking). **Never uppercase.**
- `--radius-sm` geometry — square-ish, small radius. **Not pill**; pill would read as an action.
- The blue informational badge is `--color-bg-surface` with `--color-text-secondary` text.
- The gray neutral badge is `--color-bg-muted` with `--color-text-primary` text.
- **Badges are never clickable.** If it acts, it's a button. Don't invent status colors.

## Tooltip

A short label or hint on hover or focus — naming an icon-only control, or a brief
clarification. Nothing essential goes in it: it isn't reachable on touch. Interactive content
is a Popover, and trust or purpose text is inline helper text on the field.

## Table

Rows of comparable records the user scans and compares across columns.

- Column headers use `label-sm` (11/16/500, +0.5px). **Never uppercase.**
- Row dividers `--color-border-subtle`.
- **No shadow on the table surface.** Table wrappers are elevation tier 1, outline only.
- A cell that is pending or failed stays blank, and the cause shows elsewhere in the same row.
- A cell with no value and nothing wrong shows a short reason in `--color-text-secondary`.

**On mobile a table becomes a vertical list.** Each row is a card and columns become lines
inside it. Lead with what the user needs to act or choose correctly; everything else is cut,
not shrunk. These cards run the full width of the screen — tables carry too many items for
floating cards.

## Progress bar, spinner & skeleton

- **Progress bar** — determinate progress, where the duration or step count is known. The fill is one of the four sanctioned animations, 300ms ease.
- **Spinner** — indeterminate waiting, where the duration is unknown. Not for a full-page load.
- **Skeleton** — initial load of a known layout. The shimmer is one of the four sanctioned animations. **The skeleton must match the real layout** or the content jumps when it arrives.

## Stepper

Position in a fixed, ordered flow — three to five steps where the user can go back but not
skip ahead. Every step visible, in order, at all times.

- Three states and no others: complete, current, upcoming. There is no error or skipped state.
- The marker is a 24px circle. Current is `--color-action-primary` filled with a white numeral; complete is `--color-action-secondary` with a 14px check in `--color-action-primary`; upcoming is `--color-action-disabled` with a `--color-text-disabled` numeral.
- Marker numerals and step labels are both `label-md`. Nothing here uses a detached type override.
- Color carries the state: current `--color-text-primary`, complete `--color-action-primary`, upcoming `--color-text-disabled`.
- Connectors are a 1px rule, 12px wide: `--color-field-outline` before the current step, `--color-border-medium` after it. **That colour change is what shows progress**, not the markers alone.
- Completed steps are buttons and navigate back. Current and upcoming steps are not interactive — **moving forward is earned by finishing the current step**.
- Step count is fixed for the life of the flow. Don't use a stepper where the number of steps depends on what the user answers; it promises a length it can't keep.
- Numerals always carry words. The number is the position, not the label.
- Desktop only — there is no mobile stepper. Use a different progress affordance on small viewports.

## Horizontal rule

`--color-border-subtle`, 1px.

## Ready-to-paste CSS

Implements the shape system above. Assumes the token block from
[`brand-styles.md`](./brand-styles.md) is already in the stylesheet.

```css
/* ───── Buttons — pill, three heights ───── */
.btn {
  display: inline-flex; align-items: center; gap: var(--space-2);
  height: 32px; padding: 0 var(--space-4);
  border: 0; border-radius: var(--radius-pill);
  font-family: inherit; font-size: 14px; line-height: 16px; font-weight: 500;
  letter-spacing: 0; white-space: nowrap; cursor: pointer;
  transition: background .3s ease, border-color .3s ease;
}
.btn-sm { height: 24px; padding: 0 var(--space-3); }
.btn-lg { height: 36px; padding: 0 var(--space-5); }

.btn-primary   { background: var(--color-action-primary); color: var(--color-text-on-primary); }
.btn-primary:hover  { background: var(--color-action-primary-hover); }
.btn-primary:active { background: var(--color-action-primary-active); }

.btn-secondary { background: var(--color-action-secondary); color: var(--color-text-link); }
/* 8% darker, derived from the token rather than hardcoded as a second tint */
.btn-secondary:hover { background: color-mix(in srgb, var(--color-action-secondary) 92%, #000); }

.btn-outline   { background: var(--color-bg-default); color: var(--color-text-primary);
                 border: 1px solid var(--color-field-outline); }
.btn-outline:hover { background: var(--color-bg-blue); }

.btn-ghost     { background: transparent; color: var(--color-text-link); }
.btn-ghost:hover { background: var(--color-action-secondary); }

.btn:disabled  { background: var(--color-action-disabled); color: var(--color-text-disabled);
                 border-color: var(--color-action-disabled); cursor: default; }
.btn:focus-visible { outline: 2px solid var(--color-action-primary); outline-offset: 2px; }

/* ───── Inputs & selects — 4px, 36px tall ───── */
input[type="text"], input[type="password"], input[type="email"], input[type="number"],
input[type="search"], select, textarea {
  height: 36px; padding: 0 var(--space-3); box-sizing: border-box;
  border: 1px solid var(--color-field-outline); border-radius: var(--radius-sm);
  background: var(--color-bg-default); color: var(--color-text-primary);
  font-family: inherit; font-size: 14px; line-height: 20px; letter-spacing: 0.25px;
}
textarea { height: auto; padding: var(--space-2) var(--space-3); }
:is(input, select, textarea):focus {
  outline: 2px solid var(--color-action-primary); outline-offset: -1px; border-color: var(--color-action-primary);
}
:is(input, select, textarea):disabled {
  background: var(--color-action-disabled); color: var(--color-text-disabled);
}
:is(input, select, textarea).is-error { border-color: var(--color-status-error-text); }
.field-label  { display: block; font-size: 14px; line-height: 16px; font-weight: 500;
                color: var(--color-text-primary); margin-bottom: var(--space-2); }
.field-help   { font-size: 12px; line-height: 16px; letter-spacing: 0.4px;
                color: var(--color-text-secondary); margin-bottom: var(--space-2); }
.field-error  { font-size: 12px; line-height: 16px; letter-spacing: 0.4px;
                color: var(--color-status-error-text); margin-top: var(--space-1); }
.required     { color: var(--color-status-error-text); }

/* ───── Card — 8px, soft two-layer shadow ───── */
.card {
  background: var(--color-bg-default);
  border: 1px solid var(--color-border-subtle);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-card);
  padding: var(--space-4) var(--space-5);   /* 12px/16px on clinical surfaces */
}
.card:hover.is-interactive { box-shadow: var(--shadow-hover); }
.card-title { font-size: 16px; line-height: 24px; font-weight: 700; letter-spacing: 0.15px; }

/* ───── Panel — tier 1, outline only ───── */
.panel, .table-wrap {
  background: var(--color-bg-default);
  border: 1px solid var(--color-border-subtle);
  border-radius: var(--radius-lg);
  box-shadow: none;
}

/* ───── Badge — 4px, label-sm, never uppercase ───── */
.badge {
  display: inline-block; padding: 2px var(--space-2);
  border-radius: var(--radius-sm);
  font-size: 11px; line-height: 16px; font-weight: 500; letter-spacing: 0.5px;
}
.badge-success { background: var(--color-status-success-bg); color: var(--color-status-success-text); }
.badge-error   { background: var(--color-status-error-bg);   color: var(--color-status-error-text); }
.badge-warning { background: var(--color-status-warning-bg); color: var(--color-status-warning-text); }
.badge-info    { background: var(--color-bg-surface);        color: var(--color-text-secondary); }
.badge-neutral { background: var(--color-bg-muted);          color: var(--color-text-primary); }

/* ───── Alert — status pair, no icon, left-aligned ───── */
.alert {
  border-radius: var(--radius-lg); padding: var(--space-3) var(--space-4);
  text-align: left; font-size: 14px; line-height: 20px; letter-spacing: 0.25px;
}
.alert strong { font-weight: 700; }
.alert-success { background: var(--color-status-success-bg); color: var(--color-status-success-text); }
.alert-error   { background: var(--color-status-error-bg);   color: var(--color-status-error-text); }
.alert-warning { background: var(--color-status-warning-bg); color: var(--color-status-warning-text); }
.alert-info    { background: var(--color-bg-surface);        color: var(--color-text-secondary); }

/* ───── Table — tier 1, label-sm headers, never uppercase ───── */
table { width: 100%; border-collapse: collapse; }
th {
  text-align: left; padding: var(--space-2) var(--space-3);
  font-size: 11px; line-height: 16px; font-weight: 500; letter-spacing: 0.5px;
  color: var(--color-text-secondary); background: var(--color-bg-surface);
  border-bottom: 1px solid var(--color-border-subtle);
}
td {
  padding: var(--space-3); font-size: 14px; line-height: 20px; letter-spacing: 0.25px;
  border-bottom: 1px solid var(--color-border-subtle);
}
tr:last-child td { border-bottom: 0; }
.cell-empty { color: var(--color-text-secondary); }

/* ───── Tabs ───── */
.tabs { display: flex; gap: var(--space-2); border-bottom: 1px solid var(--color-border-subtle); }
.tab {
  padding: var(--space-1) var(--space-2); height: 28px; box-sizing: border-box;
  background: none; border: 0; border-bottom: 2px solid transparent; cursor: pointer;
  font-family: inherit; font-size: 14px; line-height: 20px; font-weight: 400;
  letter-spacing: 0.25px; color: var(--color-text-secondary);
}
.tab[aria-selected="true"] {
  font-weight: 500; letter-spacing: 0.1px;
  color: var(--color-action-primary); border-bottom-color: var(--color-action-primary);
}

@media (prefers-reduced-motion: reduce) {
  * { transition: none !important; animation: none !important; }
}
```
