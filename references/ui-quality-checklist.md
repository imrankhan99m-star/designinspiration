# UI Quality Checklist

Use this checklist in **Step 6 (Visual quality review)** before you report work as done. Go through it against a rendered screenshot or the live page whenever possible. Fix every **Must** item. Fix **Should** items unless there is a stated reason not to.

Mark each item ✅ pass, ❌ fail (fix it), or ➖ not applicable.

---

## 0. Review setup

- [ ] Rendered at **desktop** (about 1440×900) and **mobile** (about 390×844). Tablet (768) if the layout changes there.
- [ ] Reviewed with **realistic data**: long names, large numbers, empty lists, many items.
- [ ] Reviewed in **both themes** if the product supports dark mode.
- [ ] If rendering was not possible, noted that the review is code-level only.

## 1. First impression (the 5-second test)

- [ ] **Must:** it's obvious what this screen is for.
- [ ] **Must:** one clear focal point and one clear primary action.
- [ ] **Should:** squinting at or blurring the screenshot shows a clear structure (not uniform noise).
- [ ] **Should:** it looks like a deliberate design, not a template. No generic AI tells: random gradients, emoji icons, identical card grids, lorem ipsum.

## 2. Visual hierarchy

- [ ] **Must:** the page title is the most prominent text in the app UI (the headline, on marketing pages).
- [ ] **Must:** heading levels are visually distinct (clear size or weight jumps).
- [ ] **Must:** at most one primary (solid accent) button per view or section.
- [ ] **Should:** secondary information is visually quieter (smaller, muted).
- [ ] **Should:** the content order matches its importance (inverted pyramid).

## 3. Typography

- [ ] **Must:** text sizes come from the type scale (count the distinct sizes; about six or fewer per screen).
- [ ] **Must:** body text is at least 14px (app) or 16px (prose and mobile); nothing below 11–12px.
- [ ] **Should:** two to three weights per screen; no faux-bold or light weights for small text.
- [ ] **Should:** prose line length is at most about 75 characters; line heights fit the size.
- [ ] **Should:** numbers in tables, KPIs and prices use tabular figures; numeric columns are right-aligned.
- [ ] **Should:** large headings use slightly tighter tracking; all-caps labels use wider tracking.
- [ ] **Should:** no awkward wraps (orphans in headings; use `text-wrap: balance`) and no unintended truncation.

## 4. Color and contrast

- [ ] **Must:** body text contrast is at least 4.5:1; large text at least 3:1. **Verified with a tool or calculation**, not by eye.
- [ ] **Must:** muted and secondary text still meets 4.5:1.
- [ ] **Must:** input borders, focus rings, icons and chart marks that carry meaning are at least 3:1 against their background.
- [ ] **Must:** meaning is never conveyed by color alone (status has an icon or label; deltas have signs or arrows).
- [ ] **Should:** the palette is mostly neutral, with one accent used for actions and selection.
- [ ] **Should:** semantic colors are used only for their meaning.
- [ ] **Should:** colors come from tokens; no stray hard-coded hex values.
- [ ] **Should (dark mode):** no pure black and white glare; elevated surfaces are lighter; accents are adjusted.

## 5. Spacing and alignment

- [ ] **Must:** spacing values come from the scale (no 13px or 27px one-offs).
- [ ] **Must:** space within groups is smaller than space between groups.
- [ ] **Must:** elements share consistent left edges; nothing is misaligned by a few pixels.
- [ ] **Should:** card padding is consistent across the page and at least as large as the gaps between cards.
- [ ] **Should:** consistent page padding; content doesn't touch the viewport edges on mobile.
- [ ] **Should:** icons are vertically centered with adjacent text; optical alignment is checked.

## 6. Component consistency

- [ ] **Must:** the same component looks the same everywhere (buttons, inputs, cards, badges).
- [ ] **Must:** one icon set, at consistent sizes and stroke widths.
- [ ] **Should:** radius values come from the radius scale; nested radii are concentric.
- [ ] **Should:** shadows come from the shadow scale; borders *or* shadows used consistently for surfaces.
- [ ] **Should:** the same action uses the same label and position across views.

## 7. Interaction states

- [ ] **Must:** hover states on all interactive elements (on pointer devices).
- [ ] **Must:** a visible `:focus-visible` style on every focusable element; tab order is logical.
- [ ] **Must:** disabled states look disabled and don't respond.
- [ ] **Must:** buttons that trigger async work show a loading state and prevent double submits.
- [ ] **Should:** active and pressed feedback; selected states are distinguishable without color alone.
- [ ] **Should:** transitions are short (150–300ms) and respect `prefers-reduced-motion`.

## 8. Data states

- [ ] **Must:** a **loading** state exists (skeletons shaped like the content, for data views).
- [ ] **Must:** an **empty** state exists, with an explanation and a next action.
- [ ] **Must:** an **error** state exists, in plain language, with a retry; failures are contained per widget where possible.
- [ ] **Should:** a distinct "no results" state for filters and searches, with a clear-filters action.
- [ ] **Should:** long content is handled: truncation with tooltips, wrapping, overflow scroll for tables.
- [ ] **Should:** large numbers are formatted (thousands separators, units, abbreviations with full values available).

## 9. Responsive behavior

- [ ] **Must:** no horizontal overflow at 360–430px widths (check `document.documentElement.scrollWidth`).
- [ ] **Must:** navigation is usable on mobile (a drawer, bottom bar or simplified nav).
- [ ] **Must:** touch targets are at least 44×44px on mobile, with adequate spacing.
- [ ] **Should:** tables turn into cards or scroll with a sticky first column.
- [ ] **Should:** multi-column layouts stack in a sensible reading order.
- [ ] **Should:** headings scale down appropriately; the hero fits the first mobile viewport.
- [ ] **Should:** safe areas are respected on mobile (notch, home indicator).

## 10. Accessibility

- [ ] **Must:** semantic elements (`button` for actions, `a` for navigation, `label` for inputs, landmarks, one `h1`).
- [ ] **Must:** icon-only buttons have accessible names.
- [ ] **Must:** images have appropriate `alt` text (or are marked decorative).
- [ ] **Must:** the page is fully keyboard operable; dialogs trap and restore focus; Escape closes overlays.
- [ ] **Should:** form errors are linked to their fields (`aria-describedby`, `aria-invalid`).
- [ ] **Should:** dynamic updates are announced where relevant (`role="status"` for toasts).
- [ ] **Should:** zooming to 200% doesn't break the layout.
- [ ] **Should:** an automated check (axe or Lighthouse) is run if available, and its issues fixed.

## 11. Content

- [ ] **Must:** no lorem ipsum, "Feature 1", or placeholder copy left unintentionally.
- [ ] **Must:** no fabricated testimonials, customer logos or statistics presented as real.
- [ ] **Should:** labels are specific (verb plus object for actions; nouns for navigation).
- [ ] **Should:** consistent capitalization (sentence case is recommended).
- [ ] **Should:** realistic sample data that exercises the layout (varied lengths, edge cases).

## 12. Code quality (design-related)

- [ ] **Must:** existing design tokens and components are reused; no duplicate near-identical components.
- [ ] **Must:** no new dependencies added without need (and none without telling the user).
- [ ] **Should:** styling follows the project's conventions (Tailwind classes, CSS modules, and so on).
- [ ] **Should:** components are small and reusable, with typed props for their variants.
- [ ] **Should:** no console errors or warnings in the browser.

---

## Reporting

In the final summary, report:

- How the review was done: "Screenshots at 1440×900 and 390×844 reviewed", or "Code-level review only (no browser available)".
- What was fixed as a result of the review.
- Any **Must** items that could not be fixed, and why.
- Any **Should** items intentionally skipped.
