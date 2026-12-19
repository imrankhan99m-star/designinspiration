# Example: Improving a Fintech Dashboard

> **User:** "Improve my fintech dashboard UI."

This is **redesign mode**. The existing product works, and the job is to make it clearer, more trustworthy and more accessible without breaking its behavior. The references are *illustrative descriptions*, not real links.

---

## Step 1: Understand the product (and audit what exists)

**Stack discovery:** React 18 + Vite, **MUI v5** with a custom theme in `src/theme.ts`, Recharts, and `react-router`. The agent will **keep MUI** and improve the theme rather than introduce Tailwind or shadcn/ui.

**Product:** an expense and cash-flow dashboard for small-business owners. It connects bank accounts and shows balances, spending by category and upcoming bills.

**Users:** non-finance founders who check it a few times a week, usually to answer "How much cash do I have, and is anything about to go wrong?"

**Audit (rendered at 1440 and 390 before any change):**

| Area | Problem observed |
|---|---|
| Hierarchy | Six KPI cards of equal size; "Total balance" is no more prominent than "Avg. transaction" |
| Color | A different saturated color per card (purple, orange, pink, cyan); red and green used decoratively |
| Typography | Proportional figures, so the amounts in the transactions table don't line up; amounts left-aligned |
| Data viz | A 9-slice pie chart for spending categories; a dual-axis chart (balance vs. transactions count) |
| Trust | Inconsistent number formats (`$12400`, `12,400.00`, `$12.4K`) on the same screen; no "last synced" time |
| Accessibility | Gray `#9e9e9e` captions on white (2.7:1); gains and losses shown by color only |
| States | A blank white page while loading; a bank-sync error shown only as a console message |
| Mobile | The table overflows; six KPI cards stack into a very long scroll |

## Step 2: Discover inspiration

Per the source-selection table: **Fintech → Mobbin (finance apps), Dribbble, Refero.**

The agent **has no browsing tools in this session.** Following the skill, it asks:

> "I can't browse in this session. If there are fintech products whose dashboards you like, share 2–3 URLs or screenshots and I'll use them. Otherwise I'll proceed from established fintech dashboard patterns and note that no external references were used."

The user shares **two screenshots**: one of their bank's business dashboard, and one of a well-known spend-management tool. The agent analyzes those, and is explicit that these are the only references.

## Step 3: Analyze the references

**From the user's two screenshots:**
- **One hero number** (available cash) at the top, very large, with the sync timestamp next to it.
- Restrained palettes: navy or near-black text, one brand accent, and red and green **only** on amounts.
- Transaction lists with merchant logos or initials, right-aligned amounts, and muted category chips.
- Spending shown as **horizontal bars sorted by amount**, not pies.

**Fintech-specific principles (from the skill's references):**
- **Trust comes from precision and consistency:** consistent number formats, clear timestamps, explicit currency, and no visual noise.
- Numbers are the content, so tabular figures, right alignment and clear signs are essential.
- **Never use color alone** for money direction: show `+`/`−`, arrows and labels.

## Step 4: Define the visual direction

```markdown
## Design direction
Personality: trustworthy, clear, calm
Style: light, high-clarity; navy-tinted neutrals (slate); single deep-blue accent; borders over shadows
Color: primary blue-700 #1d4ed8 (white text 6.7:1) · text slate-900 · muted slate-600 #475569 (7.6:1)
       positive emerald-700 #047857 (5.5:1) · negative red-700 #b91c1c (6.5:1), both with +/− and icons
Type: keep Inter; enable tabular-nums globally for numeric components; hero balance 40/600
Format: one formatter: Intl.NumberFormat(locale, {style:'currency', currency}); compact only in chart axes
Layout: hero balance card (full width on mobile, 1/2 on desktop) + 3 secondary KPIs; then cash-flow chart + upcoming bills; then transactions
States: skeletons per card; sync-error banner with "Reconnect bank" action; empty state for new accounts
```

**Why blue here, when the skill warns against default blue:** for fintech, blue is a deliberate trust signal, not a default. The agent uses a *deep* blue-700, paired with slate neutrals, and documents the reasoning.

## Step 5: Implement (in the existing MUI stack)

**Theme changes** (`src/theme.ts`):
- Palette: `primary`, `success`, `error`, `text.secondary`, `divider` updated to the values above.
- Typography: `fontFeatureSettings: '"tnum"'` in a `numeric` variant; the h-level sizes reduced to a 1.2 scale.
- Components: `MuiCard` → `variant="outlined"` by default with a 12px radius; `MuiTableCell` → a numeric alignment helper; `MuiButton` → `disableElevation`.

**Component changes:**

| Before | After |
|---|---|
| 6 equal KPI cards in rainbow colors | `BalanceHero` (available cash, 40px, "Synced 2 min ago", account breakdown) + 3 neutral `StatCard`s (Money in, Money out, Upcoming bills) |
| 9-slice pie chart | `SpendingBars`: the top 5 categories as sorted horizontal bars + "Other", with values labeled directly |
| Dual-axis chart | `CashFlowChart`: a single-axis bar chart of in versus out per week, plus a net balance line on the same scale, with a toggle for 30d/90d/12m |
| Left-aligned, inconsistent amounts | `<Money value currency sign />`: one formatter, tabular, right-aligned, `+`/`−` plus color |
| Blank loading page | `Skeleton`s matching each card's layout |
| Silent sync failure | `SyncStatus` banner: "Couldn't sync Chase ••4821. Balances may be out of date." + [Reconnect] |
| Overflowing table | Below `md`: a transaction list with merchant, date, category chip and amount |

**Accessibility additions:**
- Each chart has an `aria-label` summary ("Money out exceeded money in for 2 of the last 4 weeks") and a "View as table" toggle.
- The Money component reads "minus 1,240 dollars" via visually hidden text instead of relying on the sign glyph.
- Focus-visible rings on all interactive rows; table rows are keyboard-navigable to their detail view.

**No new dependencies.** It stays on MUI and Recharts.

## Step 6: Visual quality review

The agent re-renders at 1440 and 390 (Playwright is available locally) and goes through the checklist:

| Found | Fix |
|---|---|
| The hero balance and the account breakdown competed for attention | The breakdown dropped to 14px muted, and is collapsible on mobile |
| Chart bar colors (emerald-500 / red-500) at 2.5–3.8:1 against white | Darkened to emerald-600 / red-600 for the marks (at least 3:1) |
| The `Money` negative style was missing in one table cell renderer | Fixed. All amounts now render through `<Money>` |
| On mobile, the KPI row still made a long scroll | 3 stat cards → horizontal snap carousel, with the next card peeking |

## Step 7: Final summary (excerpt)

```markdown
**Design direction:** Trustworthy, high-clarity light UI. One hero number, restrained palette, precise and
consistent numbers.

**References:** Two screenshots provided by you (your bank's dashboard, a spend-management tool).
No external sites were accessed (no browsing available in this session).

**Improvements (before → after):**
- Hierarchy: 6 equal KPIs → 1 hero balance + 3 supporting stats
- Trust: 3 number formats → one Money formatter; added "last synced" + sync-error banner
- Data viz: 9-slice pie → sorted bars; dual-axis → single-axis in/out + net
- Accessibility: captions 2.7:1 → 7.6:1; gains/losses now use sign + icon + color; chart text summaries
- States: added skeletons, sync error, new-account empty state; mobile list layout

**Remaining:** Dark mode not in scope; merchant logos use initials until a logo source is chosen.
```
