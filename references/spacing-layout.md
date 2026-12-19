# Spacing and Layout

Consistent spacing is the cheapest way to make a UI look professional. Most "something feels off" problems are spacing problems: inconsistent gaps, equal spacing that destroys grouping, or content that doesn't align to anything.

## Contents

1. [Spacing scales](#spacing-scales)
2. [Applying space: inside vs. between](#applying-space-inside-vs-between)
3. [Grid systems](#grid-systems)
4. [Container widths](#container-widths)
5. [Responsive breakpoints](#responsive-breakpoints)
6. [Alignment](#alignment)
7. [Density management](#density-management)
8. [Layout recipes](#layout-recipes)
9. [Common mistakes](#common-mistakes)

---

## Spacing scales

Use a **4px base unit** (the most flexible for UI) with an 8px rhythm for larger gaps. Every margin, padding and gap should come from the scale.

| Token | px | Tailwind | Typical use |
|---|---|---|---|
| 0.5 | 2 | `0.5` | Hairline offsets, icon nudges |
| 1 | 4 | `1` | Icon-to-text gap in tight controls, label-to-hint |
| 2 | 8 | `2` | Icon-to-text in buttons, between related small items |
| 3 | 12 | `3` | Compact padding, list item gaps |
| 4 | 16 | `4` | **Default**: card padding (compact), form field gaps |
| 5 | 20 | `5` | Card padding (comfortable) |
| 6 | 24 | `6` | Card padding (spacious), gaps between cards |
| 8 | 32 | `8` | Between sections in an app page |
| 10 | 40 | `10` | Page padding on large screens |
| 12 | 48 | `12` | Major section breaks in apps |
| 16 | 64 | `16` | Marketing section padding (mobile) |
| 24 | 96 | `24` | Marketing section padding (desktop) |
| 32 | 128 | `32` | Hero vertical padding on large screens |

**Why steps grow:** small values need fine control (4 vs. 8), while large values only need to be clearly different (64 vs. 96). Avoid in-between values such as 14, 18 or 22. Snap them to the scale.

## Applying space: inside vs. between

**The core rule: space between groups should be larger than space within groups.** This is how proximity creates structure. See [visual-hierarchy.md](visual-hierarchy.md#visual-grouping).

A nested rhythm example for an app page:

```text
Page padding            24–32px (desktop), 16px (mobile)
Section to section      32–48px
Card to card            16–24px
Card padding            16–24px
Group inside card       16px
Label ↔ input           6–8px
Icon ↔ text             6–8px
```

**Padding proportion for controls:** horizontal padding is about twice the vertical padding. For example, a button at 8px × 16px, or a 40px-tall button with 16px horizontal padding.

**Cards:** the padding should be at least as large as the gap between cards, otherwise content looks cramped inside a spacious layout.

**Use `gap` instead of margins** in flex and grid layouts. It is easier to keep consistent and avoids margin-collapse surprises. Stack patterns: `flex flex-col gap-4`, `space-y-*`.

## Grid systems

**12-column grid** for page layouts: flexible divisions (2, 3, 4 and 6 columns), plus the classic 8 + 4 main/aside split.

| Breakpoint | Columns | Gutter | Margin |
|---|---|---|---|
| Mobile (under 640px) | 4 | 16px | 16px |
| Tablet (640–1023px) | 8 | 24px | 24px |
| Desktop (1024px+) | 12 | 24–32px | 32px or centered container |

**In practice with CSS grid,** you rarely need a literal 12-column grid in app UI. Card grids work well with auto-fit:

```css
.grid-cards { display: grid; gap: 1.5rem; grid-template-columns: repeat(auto-fill, minmax(min(280px, 100%), 1fr)); }
```

Tailwind: `grid gap-6 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4`.

**App shell layout:**

```css
.app { display: grid; grid-template-columns: 240px 1fr; min-height: 100dvh; }
@media (max-width: 1023px) { .app { grid-template-columns: 1fr; } } /* sidebar becomes a drawer */
```

**Asymmetric layouts** (for example 2:1, or a 320px fixed aside plus fluid main) feel more designed than equal columns. Use them for detail pages and settings.

## Container widths

| Content | Max width |
|---|---|
| Prose / reading | 65–75ch (about 640–720px) |
| Forms, settings | 560–720px |
| Marketing sections | 1120–1280px |
| App content | 1280–1440px, or full width for data-dense views |
| Dashboard with many columns | Full width with 24–32px side padding |

Center marketing containers with responsive side padding: `mx-auto max-w-6xl px-4 sm:px-6 lg:px-8`.

**Full-bleed backgrounds, contained content:** section backgrounds extend edge to edge, while the content inside stays in the container.

## Responsive breakpoints

Use the project's breakpoints. Tailwind's defaults are a good standard:

| Name | Min width | Target |
|---|---|---|
| (base) | 0 | Phones, about 360–430px |
| `sm` | 640px | Large phones, landscape |
| `md` | 768px | Tablets (portrait) |
| `lg` | 1024px | Tablets (landscape), small laptops |
| `xl` | 1280px | Laptops, desktops |
| `2xl` | 1536px | Large desktops |

**Mobile-first:** write the base styles for mobile, and add complexity at larger breakpoints.

**What usually changes per breakpoint:**
- **Navigation:** a bottom bar or hamburger drawer on mobile; a sidebar or top nav on desktop.
- **Columns:** cards go from 1 column to 2 to 3–4; side-by-side layouts stack.
- **Tables:** become cards or lists, or scroll horizontally with a sticky first column.
- **Typography:** large headings scale down (use `clamp()` for marketing).
- **Spacing:** section padding shrinks by about 30–50% on mobile.
- **Hidden extras:** secondary columns and decorative visuals are dropped or moved.

**Container queries** (`@container`) let components adapt to their slot instead of the viewport. They are useful for cards that appear in both sidebars and main areas.

**Test at these widths:** 375, 768, 1024, 1280 and 1440px or wider. Check the in-between widths too, by dragging the window. Breakage often appears just below a breakpoint.

## Alignment

- **Everything should align to something.** Pick a small number of vertical edges (the page margin, the content column, the card inner edge) and line content up on them.
- **Align text baselines** in horizontal rows: icon plus label plus value.
- **Optical alignment:** icons and some letters (O, A, round shapes) look misaligned when they are mathematically aligned. Nudge by 1–2px where needed. A play icon in a circle needs to shift right.
- **Number alignment:** right-align numbers in tables. Align decimals with `tabular-nums`.
- **Consistent left edges:** a page title, its description, and the first card should share the same left edge.
- **Avoid centering in app UI**, except for empty states, auth screens and modals with short content.

## Density management

Density is the amount of information per screen area. Match it to the user:

| Density | Row height | Text | Padding | For |
|---|---|---|---|---|
| Compact | 32–36px | 13–14px | 8–12px | Power users, trading, logs, spreadsheets, admin tools |
| Default | 40–48px | 14px | 12–16px | Most SaaS apps |
| Comfortable | 52–64px | 15–16px | 16–24px | Consumer apps, occasional users, touch |

**Techniques:**
- Offer a density toggle for data-heavy tables used by power users.
- Increase density by reducing padding and chrome (borders, backgrounds), **not** by shrinking text below 12–13px.
- High density needs **stronger alignment and hierarchy**, otherwise it becomes noise.
- Touch interfaces need comfortable density for interactive elements: targets of at least 44×44pt (iOS) or 48×48dp (Android).

## Layout recipes

**Page header (app):**
```html
<header class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
  <div class="space-y-1">
    <h1 class="text-2xl font-semibold tracking-tight">Projects</h1>
    <p class="text-sm text-muted-foreground">12 active projects across 3 teams.</p>
  </div>
  <div class="flex gap-2"><!-- secondary + primary actions --></div>
</header>
```

**Settings layout:** a left column with a section title and description (about 1/3), and the form fields on the right (about 2/3), with a divider between sections. On mobile, everything stacks.

**Split detail view:** a list on the left (320–400px) and the detail on the right, filling the rest. On mobile, these become separate pages.

**Marketing section:** `py-16 md:py-24`, an eyebrow, an H2 and a lead paragraph centered (max-w-2xl), then the content grid below with 48–64px between the header and the grid.

## Common mistakes

- Random values (13px, 22px, 27px) instead of the scale.
- The same gap everywhere, so the groups disappear.
- Card padding smaller than the gaps around the card.
- Content running to 1920px wide on large monitors.
- Forgetting mobile padding, so content touches the screen edges.
- Mixing `margin-top` and `margin-bottom` conventions, causing doubled or missing gaps. Prefer parent `gap`.
- Vertical rhythm broken by components with built-in margins.
