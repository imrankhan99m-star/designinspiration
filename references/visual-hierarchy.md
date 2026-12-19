# Visual Hierarchy

Hierarchy is the order in which users perceive things. Good hierarchy means a user can glance at a screen for three seconds and tell you what it is, what matters most, and what to do next.

## Contents

1. [The hierarchy toolkit](#the-hierarchy-toolkit)
2. [Primary and secondary actions](#primary-and-secondary-actions)
3. [Heading hierarchy](#heading-hierarchy)
4. [Content prioritization](#content-prioritization)
5. [Visual grouping](#visual-grouping)
6. [Focal points](#focal-points)
7. [Reading patterns](#reading-patterns)
8. [Diagnosing hierarchy problems](#diagnosing-hierarchy-problems)

---

## The hierarchy toolkit

| Lever | Raise importance | Lower importance |
|---|---|---|
| Size | Larger | Smaller |
| Weight | 600–700 | 400 |
| Color / contrast | Near-black text, accent color | Mid-gray text (still AA compliant) |
| Position | Top, left (in LTR), center of attention | Bottom, right, inside menus |
| Space | More whitespace around it | Packed with siblings |
| Containment | Its own card or surface | Inline in a list |
| Motion | Subtle entrance or emphasis | Static |

**Rule of thumb:** use two levers at a time. A heading that is larger *and* heavier is clear. One that is larger, heavier, colored, underlined and boxed is shouting.

**Prefer de-emphasis.** Most hierarchy problems are fixed by making secondary content quieter, not by making primary content louder. Typical moves: drop labels to `text-sm text-muted-foreground`, make metadata 12–13px, and lighten borders.

## Primary and secondary actions

Every view should have **at most one primary action**, the thing most users came to do.

| Level | Style | Example |
|---|---|---|
| Primary | Solid fill in the accent color, high contrast | "Create project", "Save", "Start free trial" |
| Secondary | Outline, or subtle neutral fill | "Import", "Export", "Preview" |
| Tertiary | Ghost or link style, text only | "Cancel", "Learn more", "Skip" |
| Destructive | Red, but solid fill only for the confirming step | "Delete workspace" (inside a confirm dialog) |

**Guidelines:**
- In a group, order actions by convention and keep the order consistent. A common web pattern: primary on the right in dialog footers, and on the left in page-level forms and heroes. Pick one and apply it everywhere.
- Destructive actions are rarely primary on a page. Put them in an overflow menu or a "Danger zone" section; confirm them with a dialog or offer undo.
- When there are more than about three actions, keep the most frequent 1–2 visible and move the rest into a `⋯` menu.
- A button's label states its outcome: "Send invoice", not "Submit"; "Delete 3 files", not "OK".

## Heading hierarchy

**Semantic structure:** one `<h1>` per page (the page title). Use `<h2>` for sections and `<h3>` for subsections. Never skip levels for styling reasons. Style by class, not by tag.

**Visual scale (app UI example):**

| Role | Size / weight | Use |
|---|---|---|
| Page title (h1) | 24–30px / 600 | One per page |
| Section title (h2) | 18–20px / 600 | Card groups, page sections |
| Card title (h3) | 14–16px / 600 | Card headers, panel titles |
| Overline / eyebrow | 11–12px / 500–600, uppercase, tracking +0.04–0.08em | Category labels above titles |
| Body | 14–16px / 400 | Content |
| Meta / caption | 12–13px / 400, muted color | Timestamps, helper text |

Marketing pages use a much larger top end (h1 at 40–72px). See [landing-page-design.md](landing-page-design.md).

**Pairing title and description:** a section title followed by a one-line muted description ("Manage your team's access and roles.") gives context without adding visual weight.

## Content prioritization

Before you lay anything out, rank the content:

1. **List** everything the screen could show.
2. **Tag** each item as *must see*, *should see* or *can find*, based on the main user journey from Step 1.
3. **Place:**
   - *Must see* goes above the fold, large, with prime position (top-left or top-center).
   - *Should see* is visible but secondary: lower, smaller, muted.
   - *Can find* goes behind tabs, accordions, menus or detail pages.
4. **Cut** whatever nobody would miss.

**Inverted pyramid:** put the conclusion first and the detail after. A KPI card shows the number first, then the label, then the trend, then the comparison period.

**Progressive disclosure:** summaries on the overview, details on demand (drawer, detail page, expanded row).

## Visual grouping

The Gestalt principles, applied:

- **Proximity (the strongest):** related items sit close together; unrelated groups get more space. **Space inside a group should be clearly smaller than the space between groups**, for example 8px inside and 24px between. Equal spacing everywhere destroys grouping.
- **Similarity:** items with the same function share a style. All metadata uses the same muted size.
- **Common region:** cards, panels and background tints group content. Use them when proximity alone isn't enough, and don't nest cards inside cards inside cards.
- **Alignment / continuity:** elements on a shared edge read as related. Align labels, values and actions to consistent edges.
- **Figure-ground:** overlays (modals, popovers) need clear separation: a backdrop, elevation, or a contrasting surface.

**Common fix:** a form looks messy. Group fields into labeled sections, stack each label tightly above its input (4–8px), put 16–20px between fields and 32px or more between sections.

## Focal points

A focal point is where the eye lands first. Each screen should have **one**, or two at most.

**Ways to create one:**
- **Isolation:** surround it with space.
- **Contrast:** the only saturated color on a neutral page; the only dark element on a light page.
- **Scale:** the biggest number, the biggest heading.
- **Direction:** imagery or lines pointing toward it, such as a person in a photo looking at the CTA.
- **Uniqueness:** the only element with a different shape or treatment, such as the highlighted pricing tier.

**Check:** blur the screenshot, or squint at it. Whatever is still visible is your hierarchy. If you see nothing in particular, or the wrong thing, adjust.

## Reading patterns

**F-pattern (text-heavy and app screens):** users scan across the top, then a little lower, then down the left edge. Implications:
- Put key information and navigation along the top and left.
- Start headings and list items with their most important words ("Invoice #1042 overdue", not "There is an invoice that is overdue").
- Left-align text in content areas. Center alignment breaks the left scan line.

**Z-pattern (sparse pages, heroes, marketing):** the eye goes top-left (logo) → top-right (nav or CTA) → diagonally down-left → bottom-right (CTA). Implications:
- Put the logo top-left and the primary CTA top-right in the nav.
- Hero: headline top-left or center, CTA at the end of the reading path.

**Layer-cake pattern (scannable docs):** users scan only headings. Make headings descriptive enough to work on their own.

**Data tables:** users scan down columns, not across rows. Right-align numbers so place values line up. Use tabular figures.

**RTL languages** mirror these patterns. Use logical CSS properties (`margin-inline-start`) when the product may be localized.

## Diagnosing hierarchy problems

| Symptom | Likely cause | Fix |
|---|---|---|
| "Everything looks the same" | Too little contrast between levels | Increase the size jump between levels; mute the secondary text |
| "It's noisy / busy" | Too many emphasized elements | Remove borders, reduce color, give one element dominance |
| "I don't know what to click" | No clear primary action | One solid button; demote the others |
| "Sections run together" | Equal spacing everywhere | More space between groups than within them |
| "It feels empty but cluttered" | Content scattered without alignment | Align to a grid; group related items |
| Heading hierarchy feels off | Steps too small (16→18→20) | Use a ratio of at least 1.2–1.25; see [typography-guide.md](typography-guide.md) |
