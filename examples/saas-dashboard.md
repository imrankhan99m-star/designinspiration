# Example: SaaS Project Management Dashboard

> **User:** "Build a modern project management dashboard."

This walkthrough shows how an agent using InspireUI handles the request from start to finish. The references are written as *illustrative descriptions*, not real links. In a real session, the agent lists only the actual URLs it opened.

---

## Step 1: Understand the product

The agent inspects the repository before asking anything:

```bash
cat package.json          # next 15, react 19, tailwindcss 4, lucide-react
cat components.json       # shadcn/ui present (style: new-york, baseColor: zinc)
ls components/ui          # button, card, badge, table, dropdown-menu, avatar, tabs, skeleton
grep -n "^\s*--" app/globals.css | head   # existing tokens: zinc neutrals, default primary
ls app                    # (marketing)/, (app)/projects/, (app)/settings/
```

**Findings:** Next.js App Router, Tailwind v4, and shadcn/ui with zinc neutrals. There is a `projects` table in the data layer (name, status, owner, due date, progress). There is no dashboard route yet.

**Questions asked (only the two that change the outcome):**
1. "Who is the main user: team members tracking their own work, or managers overseeing several projects?" The user answers: *team leads at 10–50 person agencies.*
2. "Do you have brand colors?" The user answers: *No. Make it feel calm and professional.*

**Product brief:**
- Team leads at small agencies who manage 5–20 concurrent client projects.
- Daily use, mostly on desktop, 10–30 minutes at a time.
- Core questions: *What's at risk? What's due this week? Who's overloaded?*
- Existing stack: Next.js, Tailwind v4, shadcn/ui (zinc). Keep it, and extend the tokens.

## Step 2: Discover inspiration

Per the source-selection table: **SaaS dashboard → Dribbble, Behance, Mobbin.**

The agent has a web search tool and a browser tool in this session. It searches:

- `site:dribbble.com project management dashboard light`
- `site:behance.net agency project dashboard`
- Mobbin requires a login the agent doesn't have, so the agent **skips it** and says so later.

It selects four references (described here generically):

| # | Source | What it is |
|---|---|---|
| A | Dribbble | A light PM dashboard with a sidebar, KPI row and timeline |
| B | Dribbble | A dark project overview with a dense task table |
| C | Behance | A case study for an agency resourcing tool (workload heatmap) |
| D | Live product docs page | A shipped issue tracker's "My work" view, used for realistic density |

## Step 3: Analyze the references

| Dimension | Synthesis |
|---|---|
| Layout | All four use a 240px left sidebar and a top bar. A, B and D put the KPI row first. C uses a 2/3 + 1/3 split |
| Hierarchy | The best ones (A, D) make *at-risk items* the focal point, not vanity totals |
| Typography | Neutral sans fonts, 14px base, semibold 24–28px page titles, tabular numbers in tables |
| Color | Neutral canvas; one accent; status colors only on badges and progress |
| Spacing | 24px card gaps, 20–24px card padding; B is denser at 16 |
| Components | Bordered cards (no heavy shadows), pill status badges, avatar stacks, slim progress bars |
| Navigation | Grouped sidebar (Workspace / Projects / Reports); ⌘K search in the top bar |
| Interaction | Row hover, a `⋯` row menu, a filter chip bar, date-range presets |
| Responsive | Not visible in the shots. Inferred: sidebar to drawer, table to cards |

- **Common patterns (follow these):** a sidebar shell, KPI row, status badges, task table.
- **Distinctive moves (borrow these):**
  - From C: a compact **team workload** bar list, which directly answers "who's overloaded?"
  - From A: a **"Needs attention"** panel that elevates at-risk projects.
- **Pitfalls (avoid these):** B's gray-on-dark labels look about 3:1 and would fail AA. A's six KPI cards are more than the questions require.

## Step 4: Define the visual direction

```markdown
## Design direction
Personality: calm, organized, quietly confident
Style: light-first, zinc neutrals, single teal accent, hairline borders, no decorative gradients
Color: primary teal-700 (#0f766e: white text 5.5:1) · neutrals zinc · success emerald · warning amber · danger red
Type: Geist Sans (already loaded) · scale 12/14/16/20/24 · tabular-nums for all numbers
Spacing: 4px base · page padding 24/32 · card gap 24 · card padding 20 · section gap 32
Radius: 6 controls · 10 cards · full for badges/avatars
Shadow: none on cards (borders) · md for menus · lg for dialogs
Components: extend shadcn/ui; add KpiCard, ProjectHealthBadge, WorkloadBar, AttentionList
States: skeleton per widget · empty first-run state with "Create project" · per-widget error w/ retry
```

**Why teal instead of default blue:** the user asked for "calm and professional". Teal reads calm and distinct, and it avoids the generic framework blue. teal-700 passes AA with white text.

**Layout plan (desktop):**

```text
Sidebar | Header: "Overview" · "Week of Mar 3" · [Filter] [+ New project]
        | KPI ×4: Active projects · Due this week · At risk · Team utilization
        | [ Needs attention (2/3) ]  [ Team workload (1/3) ]
        | [ Projects table (full width): name · client · owner · status · progress · due ]
```

## Step 5: Implement

**Files the agent creates or changes:**

```text
app/globals.css                         # add teal primary + success/warning tokens (light & dark)
app/(app)/layout.tsx                    # AppShell with sidebar + top bar
app/(app)/dashboard/page.tsx            # page composition
app/(app)/dashboard/loading.tsx         # skeleton matching final layout
components/app-sidebar.tsx              # grouped nav, active state via aria-current
components/dashboard/kpi-card.tsx       # value, label, delta (icon + sign + color), period
components/dashboard/attention-list.tsx # at-risk projects with reason + owner + CTA
components/dashboard/workload-bars.tsx  # per-person utilization bars (>100% flagged)
components/dashboard/projects-table.tsx # sortable, row menu, mobile card layout
components/dashboard/empty-state.tsx    # first-run state
```

**Notable implementation decisions:**
- The tokens go in `globals.css` (`--primary`, `--success`, `--warning`, plus `@theme inline` mappings). The components use only semantic classes (`bg-primary`, `text-muted-foreground`).
- **KPI delta logic** knows the metric's direction: for "At risk", up is bad and shows red.
- **Utilization over 100%** shows a warning-colored bar, an "Over capacity" label and the percentage. It never relies on color alone.
- The table uses `tabular-nums`, right-aligned numbers, relative due dates with an absolute tooltip, and `aria-sort` on sortable headers. Below `md`, it renders as cards.
- **No new dependencies.** The workload bars are plain divs, so no chart library is needed.

## Step 6: Visual quality review

The agent starts `next dev`, captures 1440×900 and 390×844 screenshots with Playwright, and goes through the checklist.

| Found | Fix |
|---|---|
| Five different font sizes in the KPI cards (11, 12, 13, 14, 28) | Snapped to 12 / 14 / 28 |
| The "Needs attention" panel and the table had equal visual weight | Panel title raised to 16/600; table header made quieter |
| Muted labels were `zinc-400` (2.6:1) | Changed to `muted-foreground` (zinc-500, 4.8:1) |
| Mobile: the table overflowed by 120px | Card layout below `md` confirmed; overflow fixed |
| No visible focus on sidebar links | Added a `focus-visible:ring-2 ring-ring` |

The agent re-captures the screenshots and confirms the fixes.

## Step 7: Final summary (as delivered to the user)

```markdown
## InspireUI summary

**Design direction:** Calm, organized light UI: zinc neutrals, a single teal accent, hairline-bordered
cards, and a layout built around "what needs my attention" rather than vanity totals.

**References:** 2 Dribbble shots, 1 Behance case study, 1 public product page (URLs listed below).
Mobbin was skipped (requires login).
- <url A>: KPI-first layout; attention panel
- <url C>: workload visualization idea
- ...

**Key design decisions:**
- "Needs attention" is the focal point (2/3 width): team leads' #1 question is risk.
- Teal-700 primary: calm and distinct from default blue; 5.5:1 with white text.
- Workload bars instead of a chart library: answers "who's overloaded?" with zero dependencies.

**Files changed:** app/globals.css, app/(app)/layout.tsx, app/(app)/dashboard/{page,loading}.tsx
**Components created:** AppSidebar, KpiCard, AttentionList, WorkloadBars, ProjectsTable, EmptyState

**Verification:** Screenshots reviewed at 1440×900 and 390×844; 5 issues found and fixed.

**Remaining issues:** Dark-mode chart colors not yet tuned; date-range filter is UI-only (not wired to the query).
```
