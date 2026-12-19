# Component Patterns

Specifications for the components that make up most product UIs. Values assume a 4px spacing base and a 14px default UI text size. Adapt them to the project's existing tokens. If the project uses shadcn/ui, MUI or another library, **restyle and compose its components; don't rebuild them**.

## Contents

1. [Universal interaction states](#universal-interaction-states)
2. [Buttons](#buttons)
3. [Cards](#cards)
4. [Inputs](#inputs)
5. [Dropdowns and selects](#dropdowns-and-selects)
6. [Dialogs](#dialogs)
7. [Tables](#tables)
8. [Tabs](#tabs)
9. [Badges](#badges)
10. [Navigation](#navigation)
11. [Tooltips](#tooltips)
12. [Toasts](#toasts)
13. [Radius, shadow and icon conventions](#radius-shadow-and-icon-conventions)

---

## Universal interaction states

Every interactive component needs these:

| State | Treatment |
|---|---|
| Default | Resting style |
| Hover | Subtle background or border shift (about 4–8% darker or lighter); `cursor: pointer` |
| Active / pressed | Slightly darker than hover, or `scale(0.98)` / `translateY(1px)` |
| Focus-visible | A 2px ring with an offset of 2px, at 3:1 or more contrast; **never `outline: none` without a replacement** |
| Disabled | Opacity of about 0.5, `cursor: not-allowed`, no hover effect; explain why if it isn't obvious |
| Loading | A spinner replaces or precedes the label; keep the width stable; `aria-busy`; block double submits |
| Selected / checked | A primary-tinted background or a check indicator; not color alone |
| Error / invalid | A danger border plus an icon plus a message; `aria-invalid` |

Transitions: `transition-colors` at 150ms for color changes. Avoid animating layout properties.

## Buttons

**Variants:**

| Variant | Style | Use |
|---|---|---|
| Primary | Solid `primary` background, `primary-foreground` text | The single main action per view |
| Secondary | `secondary` / `muted` fill, or an outline with a `border` and `background` | Supporting actions |
| Outline | 1px border, transparent background | Secondary actions on colored or busy surfaces |
| Ghost | Transparent; hover shows `muted` | Toolbars, tertiary actions, icon buttons |
| Link | Text with an underline on hover | Inline navigation |
| Destructive | Solid `destructive` | Confirming a destructive action (inside a dialog) |

**Sizes:**

| Size | Height | Padding (x) | Text | Icon |
|---|---|---|---|---|
| sm | 32px | 12px | 13–14px | 16px |
| md (default) | 36–40px | 16px | 14px | 16px |
| lg | 44–48px | 20–24px | 15–16px | 18–20px |
| icon | 32/36/40px square | 0 | n/a | 16–20px |

**Guidelines:**
- Font weight 500; radius from the radius scale (6–8px is typical for apps; a pill shape for marketing or friendly brands, used consistently).
- The icon goes before the label for actions ("+ New project") and after it for navigation ("Continue →"). Gap 6–8px.
- **Icon-only buttons need an `aria-label`** and ideally a tooltip.
- Labels are verbs plus an object: "Create invoice", "Export CSV". Use sentence case.
- Full-width buttons on mobile forms and in narrow dialogs; auto-width in desktop toolbars.
- In groups, give buttons consistent heights, and keep only one primary button.

## Cards

- **Surface:** `card` background, a 1px `border`, the radius from the scale (8–12px for apps, 12–24px for marketing), with no shadow or `shadow-sm`.
- **Padding:** 16–24px; consistent across cards on the same page.
- **Header:** a title (14–16px, 600), an optional description (muted 13–14px), and actions on the right (ghost icon buttons or a `⋯` menu).
- **Content → footer:** separate them with space, or with a top border for footers that hold actions.
- **Clickable cards:** the whole card is the target (use a link covering the card, or wrap it in an `<a>`); a hover border or shadow change; a focus ring on the card. Avoid nested interactive elements, or handle them carefully.
- **Don't nest cards in cards.** Use dividers, `muted` sub-sections, or spacing instead.
- **Variety:** not every card should look identical. KPI cards, chart cards and list cards can share the surface style while having different internal layouts.

## Inputs

**Anatomy:** label → (optional hint) → input → helper or error text.

| Property | Value |
|---|---|
| Height | 36–40px (desktop), 44–48px (mobile/touch) |
| Padding (x) | 12px |
| Font | 14px (desktop); **16px or more on mobile** |
| Border | 1px `input` border; radius matching buttons |
| Placeholder | Muted (`#a1a1aa`-ish); an example value, not the label |
| Focus | Border in `primary` or `ring`, plus a 2–3px ring at 30–40% opacity |
| Error | `destructive` border and ring, an error icon, a message below in the danger color |
| Disabled | `muted` background, reduced opacity |

**Guidelines:**
- **Always use a visible `<label>`** linked with `for`/`id`. Placeholder-only labels disappear while typing and fail accessibility.
- Mark optional fields "(optional)" instead of marking every required field with an asterisk, when most fields are required.
- Helper text (12–13px muted) explains the format. Errors replace the helper text, are linked with `aria-describedby`, and say how to fix the problem: "Enter an email like name@company.com".
- Validate on blur and on submit, not on every keystroke (except for live constraints like password rules).
- **Leading icons** (search, currency) and **trailing elements** (clear, show/hide, units) live inside the input's padding.
- Width should hint at the expected length: a postcode field shouldn't be full width on desktop.
- **Textarea:** at least 3 rows, resizable vertically, with a character count if there is a limit.
- **Checkbox / radio / switch:** a 16–20px control with a 44px tap target on touch; the label is clickable. Use a switch for immediate on/off settings, and a checkbox for form choices that are submitted later.

## Dropdowns and selects

| Component | Use |
|---|---|
| Native `<select>` | Simple forms, mobile web (the native picker is excellent on mobile) |
| Custom Select (for example Radix/shadcn) | When you need styled options, icons or descriptions |
| Combobox (searchable) | More than about 10 options, or user-typed values |
| Dropdown menu | **Actions** (Edit, Duplicate, Delete), not form values |
| Multi-select | Chips in the trigger, checkboxes in the list, "Clear" and "Select all" |

**Guidelines:**
- The menu is at least as wide as the trigger; max height of about 300px with scrolling; 32–36px option height.
- The selected option shows a check; the hovered or keyboard-active option has a `muted` background.
- **Keyboard:** arrow keys move, Enter selects, Escape closes, typing jumps to matches. Use a headless library (Radix, Headless UI, React Aria, Ark UI) rather than hand-rolling the accessibility.
- **Menus:** group the items with separators and labels; put destructive items last, in the danger color; show keyboard shortcuts right-aligned and muted.
- Position with collision detection, so the menu flips up near the viewport bottom.

## Dialogs

| Type | Use |
|---|---|
| Modal dialog | Focused tasks and confirmations that block the page |
| Alert dialog | Destructive confirmations: "Delete project?" |
| Sheet / drawer | Larger forms, detail views, mobile actions (a bottom sheet) |
| Popover | Small, non-blocking contextual UI (filters, quick edit) |

**Anatomy:** a title (18px, 600) → a description (muted 14px) → content → a footer with actions (secondary then primary, right-aligned on desktop; stacked full width on mobile, primary on top or bottom per platform convention).

**Guidelines:**
- Width 400–560px for confirmations and forms, up to 720–800px for complex content; padding of 24px; a larger radius than cards (12–16px); `shadow-lg`; a backdrop of black at 40–60% opacity, optionally blurred.
- **Accessibility:** trap the focus inside, return the focus to the trigger on close, close on Escape, `role="dialog"` with `aria-modal` and `aria-labelledby`. A headless library handles this.
- **Destructive confirmations** name the specific object and the consequence: "Delete 'Q3 Roadmap'? This permanently deletes 24 tasks." For severe actions, require typing the name. For reversible actions, prefer an **undo toast** to a confirmation.
- Never stack dialogs. Don't use a modal for content users need to reference alongside the page.
- Mobile: dialogs become full-screen or bottom sheets.

## Tables

See [dashboard-design.md](dashboard-design.md#tables) for the full table guidance. Component-level specs:

- Header 40px high, 12–13px weight 500 muted, `bg-muted/50` optional; body rows 44–52px; cell padding 12–16px horizontally.
- Use `<table>` semantics (`thead`, `th scope="col"`) for data tables, not div grids.
- Sortable headers are buttons with `aria-sort` on the `th`, and show a sort icon.
- Selection: a checkbox column 40px wide; the header checkbox has an indeterminate state.
- Truncate long text with a tooltip; never let one cell blow up the column widths (`table-layout` or explicit widths).

## Tabs

| Style | Use |
|---|---|
| **Underline tabs** | Page-level sections (Overview · Activity · Settings) |
| **Segmented / pill tabs** | Switching views of the same data (Day · Week · Month), compact toggles |
| **Vertical tabs** | Settings pages with many sections (consider sidebar navigation instead) |

**Guidelines:**
- The active tab: foreground text plus a 2px primary underline, or a `background` pill on a `muted` track (segmented). Inactive tabs are muted, with a foreground color on hover.
- Use 2–7 tabs. Don't wrap them onto two lines; make them horizontally scrollable on mobile.
- Labels are short nouns, optionally with a count ("Open · 12").
- **Accessibility:** `role="tablist"`, `tab`, `tabpanel`; arrow keys move between tabs. Reflect the page-level tab state in the URL.
- Tabs switch content within the same context. Use links or nav for navigating to different pages.

## Badges

- **Size:** height 20–24px, padding 6–10px horizontally, 12px text, weight 500; radius full (pill) or 4–6px, used consistently.
- **Variants:** neutral (`muted` background), primary, success, warning, danger, info. Subtle style (a tinted background with dark text) by default; solid style only for high-emphasis counts.
- **Status badges:** a dot plus a label ("● Active") or an icon plus a label. Never color alone.
- **Count badges** on icons: a small circle, 16–20px, top-right; "99+" overflow.
- Keep the labels short (1–2 words), in sentence case. Map each status to the same color everywhere.

## Navigation

- **Sidebar and top nav:** see [dashboard-design.md](dashboard-design.md#sidebars). **Mobile tab bars:** see [mobile-ui-design.md](mobile-ui-design.md#bottom-navigation).
- **Nav items:** 32–40px high, a 16–20px icon plus a 14px label (weight 500), radius 6px, `muted` hover, and a clear active state (`aria-current="page"`).
- **Breadcrumbs:** muted links separated by `/` or a chevron; the current page in foreground, not linked. Collapse the middle items on mobile.
- **Pagination:** previous and next plus page numbers (with ellipses), or "Load more"; show the range ("1–20 of 240").
- **Steppers** for multi-step flows: numbered steps with completed, current and upcoming states. Allow going back.

## Tooltips

- **For supplementary info only:** icon-button labels, truncated text, keyboard shortcuts, definitions. **Never put essential information or interactive content in a tooltip.**
- **Style:** a dark surface (`foreground` background, `background` text) or a popover surface; 12–13px; padding 6–8px horizontally and 4–6px vertically; radius 6px; max-width about 240px.
- **Behavior:** appears on hover after a delay of about 300–500ms (instantly when moving between adjacent triggers), on keyboard focus too, dismissible with Escape, positioned with collision detection.
- **Touch devices have no hover.** Don't depend on tooltips for mobile users. Use visible labels or a tap-to-open popover.
- **Accessibility:** link the tooltip with `aria-describedby`. For icon-only buttons, the `aria-label` provides the name and the tooltip is a visual echo.

## Toasts

- Position bottom-right (desktop) or bottom-center (mobile, above the tab bar). Show at most 3 stacked.
- Content: an icon, a short message, an optional action ("Undo", "View"), and a close button.
- Auto-dismiss after about 4–6s; pause on hover; errors needing action persist until dismissed.
- Announce with `role="status"` (polite) or `role="alert"` (errors).
- Don't use toasts for form validation errors. Put those inline.

## Radius, shadow and icon conventions

**Radius scale (pick one family and stick to it):**

| Style | sm (inputs, badges) | md (buttons) | lg (cards) | xl (dialogs, marketing) |
|---|---|---|---|---|
| Sharp / technical | 2 | 4 | 6 | 8 |
| Balanced (most SaaS) | 4–6 | 6–8 | 10–12 | 16 |
| Soft / friendly | 8 | 10–12 | 16 | 24 |

**Nested radius rule:** inner radius = outer radius − padding, so that nested corners look concentric.

**Shadow scale (light mode):**

| Token | Use | Example |
|---|---|---|
| `shadow-xs` | Inputs, subtle lift | `0 1px 2px rgb(0 0 0 / 0.05)` |
| `shadow-sm` | Cards (if not using borders) | `0 1px 3px rgb(0 0 0 / 0.08), 0 1px 2px rgb(0 0 0 / 0.04)` |
| `shadow-md` | Dropdowns, popovers | `0 4px 12px rgb(0 0 0 / 0.08)` |
| `shadow-lg` | Dialogs, sheets | `0 12px 32px rgb(0 0 0 / 0.12)` |

Tint shadows toward the neutral temperature for a richer look: use a slate- or stone-tinted shadow instead of pure black. In dark mode, express elevation with lighter surfaces and borders instead.

**Icons:**
- One icon set (Lucide is a good default; it pairs with shadcn/ui), at fixed sizes: 16px inline and in buttons, 20px in nav, 24px standalone. Use the same stroke width everywhere (1.5–2).
- Icons inherit `currentColor`; muted by default, foreground or primary when active.
- Decorative icons get `aria-hidden="true"`; meaningful standalone icons need an accessible label.
- Avoid emoji as UI icons.
