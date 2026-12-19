# Dashboard Design

A dashboard exists to answer the user's questions quickly: *How are we doing? What changed? What needs my attention? What do I do next?* Design for those questions, not for showing every available metric.

## Contents

1. [Start with questions, not widgets](#start-with-questions-not-widgets)
2. [SaaS dashboard layouts](#saas-dashboard-layouts)
3. [Sidebars](#sidebars)
4. [Navigation](#navigation)
5. [Analytics cards (KPIs)](#analytics-cards-kpis)
6. [Tables](#tables)
7. [Charts](#charts)
8. [Filters](#filters)
9. [Data visualization principles](#data-visualization-principles)
10. [Empty, loading, and error states](#empty-loading-and-error-states)
11. [Dashboard review checklist](#dashboard-review-checklist)

---

## Start with questions, not widgets

1. List the **top 3–5 questions** the primary user asks when they open the dashboard.
2. Map each question to the **minimum visualization** that answers it.
3. Order them by frequency and urgency.
4. Everything else belongs on drill-down pages.

| Dashboard type | Primary question | Typical content |
|---|---|---|
| Operational (project management, support, ops) | "What needs my attention now?" | Task lists, alerts, statuses, due dates |
| Analytical (product analytics, BI) | "What's the trend and why?" | Time-series charts, breakdowns, filters, comparisons |
| Strategic / executive | "Are we on track?" | KPIs vs. targets, a few trend lines |
| Personal / home (banking, fitness) | "What's my status?" | One hero number, recent activity, quick actions |

## SaaS dashboard layouts

**The classic app shell:**

```text
┌──────────┬──────────────────────────────────────────────┐
│          │ Top bar: breadcrumb/title · search · user    │
│ Sidebar  ├──────────────────────────────────────────────┤
│ 240px    │ Page header: title, description, actions     │
│          │ KPI row (3–4 cards)                          │
│ Nav      │ Primary chart (wide) │ Secondary panel       │
│ groups   │ Table / activity list (full width)           │
│          │                                              │
└──────────┴──────────────────────────────────────────────┘
```

**Layout rules:**
- **KPI row first** (3–4 cards; 5 at most on wide screens), then the main chart, then detail. This follows the inverted pyramid.
- **Vary the card sizes by importance.** The main chart spans 2/3, and a supporting list or donut takes 1/3. A uniform grid of identical cards is the most generic dashboard look.
- **Canvas and cards:** off-white canvas with white cards and 1px borders, or a white canvas with subtle `muted` sections. Use 16–24px gaps.
- **Page width:** analytics dashboards can go full width. For mostly-text dashboards, cap the width around 1440px.
- **Above the fold** (at about 1440×900): the user should be able to answer their #1 question without scrolling.

**Alternative layouts:**
- **Top nav only** (no sidebar): for apps with 3–6 sections. It gives more horizontal room for data.
- **Collapsed icon rail (56–72px) plus a contextual secondary sidebar:** for complex products with deep sections (like an IDE or Linear-style tools).
- **Split view:** a list plus a detail pane, for inboxes, tickets and CRMs.

## Sidebars

**Anatomy, top to bottom:** workspace or org switcher → primary nav → secondary groups → bottom section (settings, help, user profile).

| Property | Recommendation |
|---|---|
| Width | 220–280px expanded, 56–72px collapsed |
| Item height | 32–36px (compact) or 40px |
| Icon | 16–20px Lucide or similar, the same stroke width everywhere |
| Label | 14px, weight 500 |
| Group heading | 11–12px uppercase muted, or 12px semibold muted |
| Active state | Subtle background (`muted`) plus foreground text, or a primary-tinted background plus primary text; optionally a 2px indicator bar |
| Hover state | A lighter version of the active background |
| Surface | The same as the canvas with a right border, or slightly darker or lighter than the content |

**Guidelines:**
- Use **5–9 primary items**. Group the rest under headings ("Workspace", "Reports").
- Badges for counts ("Inbox 12") should be quiet: muted pills, using the primary color only for urgent items.
- On collapse, show tooltips with the labels. Preserve the user's collapse preference.
- Mobile: the sidebar becomes a drawer (a sheet from the left) or a bottom navigation bar for the top 4–5 items.
- A dark sidebar with a light content area is a valid style, but it adds visual weight. Use it for brand-forward products, not by default.

## Navigation

- **Wayfinding:** the active nav state, a page title matching the nav label, breadcrumbs for nested pages ("Projects / Apollo / Settings").
- **Global search / command palette** (`⌘K`): expected in modern SaaS. It reaches pages, records and actions.
- **Tabs** for sibling views within a page (Overview · Activity · Settings). Keep the tab state in the URL.
- **Top bar contents:** search, notifications, help, and the user menu (avatar). Keep it uncluttered: 3–5 items.
- **Contextual actions** live in the page header, not in the global top bar.

## Analytics cards (KPIs)

**Anatomy:**

```text
┌─────────────────────────────┐
│ Label (muted, 14px)    [i]  │
│ $48,210  (28–32px, 600,     │
│           tabular-nums)     │
│ ▲ 12.4%  vs last month      │
│ (green + icon) (muted 12px) │
│ ▁▂▃▅▆▇ optional sparkline   │
└─────────────────────────────┘
```

**Guidelines:**
- **The number is the hero.** Make it the largest and boldest element, with tabular figures.
- **Always give context:** a comparison (vs. the previous period or a target), the period ("Last 30 days"), and units.
- **Delta styling:** an arrow or sign *plus* color (green up, red down), but invert the colors for metrics where down is good (churn, costs, response time).
- **Human-scale formatting:** `$48.2k` or `$48,210` depending on the precision needed. Be consistent within a row.
- **Sparklines** add trend at a glance. Keep them axis-free and subtle, and use the primary color or a neutral.
- Clickable KPI cards should drill down to the detail. Give them hover affordance.
- Avoid big decorative icons in colored circles in every card. That is a template tell. One small muted icon is fine.

## Tables

Tables are where users spend their time in B2B apps. Design them carefully.

**Structure:**
- **Header:** 12–13px, weight 500, muted color, sentence case (or small uppercase with tracking). Sticky on scroll for long tables.
- **Rows:** 40–52px default density, with 1px horizontal dividers *or* zebra striping (not both). No vertical lines unless the table is spreadsheet-like.
- **Cell alignment:** text left, numbers **right** (with `tabular-nums`), status badges left, actions right.
- **First column:** the primary identifier (name, plus an avatar or icon), in a stronger weight. It can be sticky on horizontal scroll.
- **Row hover:** a subtle `muted` background. Make the whole row clickable if it opens a detail view.
- **Row actions:** a `⋯` menu on the right, optionally revealed on hover, but always reachable by keyboard and always visible on touch.

**Features (add based on need):**
- Sorting (an indicator on the active column, `aria-sort`), pagination or virtualization, column visibility, bulk select with a contextual action bar, inline status editing, density toggle, and CSV export.
- Use **pagination** for discrete records, and **infinite scroll** for feeds. Show "1–20 of 1,284".

**Mobile:** convert rows to stacked cards (primary field, two key fields, status), or allow horizontal scroll with a sticky first column. Never just squeeze the columns.

**Cell content patterns:** status → badge; person → avatar plus name; date → relative ("3d ago") with an absolute tooltip; money → formatted with currency; progress → a slim bar plus a percentage.

## Charts

**Choose the chart for the question:**

| Question | Chart |
|---|---|
| Change over time | Line (continuous), area (volume), or bar (discrete periods) |
| Compare categories | Horizontal bar, sorted |
| Part-to-whole (2–5 parts) | Stacked bar, or donut with a center total (sparingly) |
| Distribution | Histogram, box plot |
| Relationship | Scatter |
| Progress to goal | Progress bar, bullet chart |
| Single value | A KPI card, not a chart |
| Geographic | Choropleth map (only if geography matters) |

**Avoid:** 3D charts, pie charts with more than 5 slices, dual-axis charts (they mislead), and gauges for anything but a single value with thresholds.

**Styling charts to match the UI:**
- Gridlines: horizontal only, very light (the `border` color), or none.
- Axes: muted 12px labels, few ticks, formatted values (`$10k`, not `10000`).
- Lines: 2px, with rounded joins. Bars: a small radius (2–4px) on the top corners, and gaps of about 30–40% of the bar width.
- **Tooltips** on hover show exact values, the date and all series values.
- **Legends:** direct labels on lines where possible. Otherwise a compact legend at the top.
- Charts should start the y-axis at zero for bars. Lines can use a non-zero baseline when the variation matters, but label it clearly.

**Libraries:** use what the project has. Common choices are Recharts (and shadcn/ui charts, which build on it), Chart.js, ECharts, Visx, Nivo, Tremor, and native SVG for sparklines. Don't add a chart library for one sparkline.

## Filters

- **Placement:** a filter bar above the content it filters, left-aligned, with active filters shown as removable chips.
- **Date range:** the most common filter. Offer presets (Today, 7d, 30d, 90d, YTD, Custom), and show the active range in the page header.
- **Common filters visible, advanced filters in a "Filters" popover or drawer.** Show the count of active filters on the button.
- **Search** within lists: debounced, with clear placeholder text ("Search projects...").
- **Clear all** when any filter is active.
- **Persist the filter state in the URL** for shareable views.
- **Zero results after filtering** has its own empty state ("No projects match these filters" plus a "Clear filters" button), distinct from "no data yet".

## Data visualization principles

- **Maximize the data-ink ratio:** remove chart junk (heavy borders, backgrounds, redundant labels, 3D effects).
- **Use color with intent:** a neutral for context, and the primary or accent for the focus series. Use semantic colors only for semantic meaning.
- **Compare apples to apples:** consistent scales across small multiples; the same time window across cards.
- **Annotate:** mark notable events ("Launched v2") and targets (a dashed goal line).
- **Precision matching:** don't show `$48,210.37` in a KPI when `$48.2k` answers the question. Keep the precise value in a tooltip.
- **Accessibility:** don't rely on color alone. Provide text summaries or table alternatives for key charts, and make sure the marks meet 3:1 contrast against the background.

See [color-systems.md](color-systems.md#data-visualization-colors) for chart palettes.

## Empty, loading, and error states

| State | Pattern |
|---|---|
| **First use (no data yet)** | An illustration or icon (subtle), a headline about the value ("Track your first project"), one sentence, a primary CTA, and optionally sample data or a "Learn how" link |
| **No results (filters)** | "No results for 'xyz'", with a clear-filters action |
| **Loading** | Skeleton cards, rows and charts in the *final layout shape*; a shimmer is optional. Avoid a full-page spinner |
| **Partial loading** | Each widget loads independently with its own skeleton |
| **Error (widget)** | Contained to the widget: "Couldn't load revenue data" plus Retry; the rest of the dashboard stays usable |
| **Error (page)** | A plain-language explanation, a retry, and a link to status or support |
| **Permissions** | Explain why the content is hidden and who can grant access |

Empty states are onboarding. Use them to teach and to drive the first action.

## Dashboard review checklist

- [ ] The primary user's #1 question is answered above the fold.
- [ ] KPIs have context: the period, a comparison, and units.
- [ ] Card sizes reflect importance; the layout is not a uniform grid.
- [ ] Numbers use tabular figures and are right-aligned in tables.
- [ ] Charts match the questions; no 3D, no pie charts with too many slices.
- [ ] Filters are visible, removable, and reflected in the URL.
- [ ] Every widget has loading, empty and error states.
- [ ] The sidebar active state is clear, and the nav labels match the page titles.
- [ ] Mobile: the nav collapses and tables turn into cards or scroll.
- [ ] Colors: neutral base, one accent, semantic colors only for meaning, and AA contrast.
