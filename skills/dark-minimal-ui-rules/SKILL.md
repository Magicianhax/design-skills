---
name: Dark minimal UI rules
description: Use when designing, critiquing, or specifying dark minimal web/app UI, covering corner radius scales, nested radii, hairline borders, typography scale, tabular numbers, measure, and palette discipline.
---

# Dark minimal UI rules

Quick reference for spacing, corner radius, borders, and typography when designing or reviewing clean dark interfaces.

## Always respect the product palette first
- When working on an existing site or app, use its own color tokens and surface values. Never inject unrequested neon or generic accent hues.
- Reserve semantic green, red, and amber strictly for positive/negative numbers, deltas, and warnings — never for body copy or decorative flair.
- One clear primary action per view.

## Corner radius & spacing
- **Scale:**
  - `4px`: subtle tags, table cells, tooltips, code blocks, small badges.
  - `8px`: dense list items, dropdown menus, compact cards.
  - `12–16px`: buttons, inputs, selects, toasts, small panels.
  - `24px+`: modals, sheets, hero cards, large sections.
  - `999px` (full pill): avatars, chips, toggles, status dots, filter pills.
- **Nested radius formula:** `inner radius = outer radius − padding` (or step down one level, e.g., `24 → 12`, `16 → 8`). If `padding >= outer radius`, inner corners can be square or `4px`.
- **Padding rule:** keep `padding >= radius` roughly (`12px` dense, `16–24px` default, `32px+` hero/modal). Vertical padding equal to or slightly less than horizontal. Gap between stacked items ≈ half the padding.
- **Edges on dark UI:** a `1px` hairline light border (white at `6–10%` opacity) usually reads cleaner than heavy drop shadows. Media inside rounded boxes needs `overflow: hidden` or its own matching radius. For offset focus rings: `ring radius = radius + offset`.

## Typography
- **Max 2 font families:** one neo-grotesque sans for UI + one mono (or `tabular-nums` on the sans) for prices, percentages, timestamps, and addresses so columns never jitter. No serif inside dense app UI.
- **Scale, line-height & tracking:** *(bigger text = tighter; smaller/caps = looser)*
  - Display (`48–64px`, `700–800`): `lh 1.0–1.1`, `tracking -0.03em`
  - H1 (`32–40px`, `700`): `lh 1.15–1.2`, `tracking -0.02em`
  - H2/H3 (`20–24px`, `600`): `lh 1.25–1.3`, `tracking -0.01em`
  - Body (`15–16px`, `400`): `lh 1.5–1.65`, `tracking 0`
  - Small/caption (`12–13px`, `500`): `lh 1.4`, `tracking 0 to +0.01em`
  - Label/overline (`11–12px`, `600 caps`): `lh 1.2`, `tracking +0.08 to +0.12em`
  - Data (mono `14–16px`, `500`, `tabular-nums`): `lh 1.3`, `tracking 0`
- **Hierarchy:** create contrast through weight and text value before reaching for larger font sizes.
- **Contrast & measure:** aim for `>= 4.5:1` (`7:1` ideal) on body text, `>= 3:1` on large text. Cap prose line length at `60–75ch` (`max-width: 65ch`), captions at `40–60ch`, and let data tables/charts span full width. Use `text-wrap: balance` on headings.

## Design-prompt review rule
- When handing UI guidance to a coding agent, describe the feel, friction, and problems clearly across pages instead of over-prescribing individual CSS values.
- Prefer one finished, high-taste screen or concrete product rethink over generic template dashboards of equal stat boxes.
