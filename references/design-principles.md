# Design Principles

These principles sit behind every other reference in this skill. Use them to make decisions, and to explain those decisions in your summary. Each section gives the principle, how to apply it in UI code, and the most common ways it goes wrong.

## Contents

1. [Visual hierarchy](#1-visual-hierarchy)
2. [Consistency](#2-consistency)
3. [Contrast](#3-contrast)
4. [Simplicity](#4-simplicity)
5. [Affordance](#5-affordance)
6. [Feedback](#6-feedback)
7. [Cognitive load](#7-cognitive-load)
8. [Information architecture](#8-information-architecture)
9. [Using principles to make decisions](#using-principles-to-make-decisions)

---

## 1. Visual hierarchy

**Principle:** importance should be visible. The most important element on the screen should be perceived first, the next most important second, and so on.

**Apply it:**
- Decide on the ranking *before* styling. Write it down: "1. Revenue this month, 2. Trend chart, 3. Recent transactions, 4. Everything else."
- Express rank through **size, weight, color, contrast, position and space**. Use two or three of these at once, not all six.
- De-emphasizing secondary content is often more effective than emphasizing primary content. Make labels and metadata quieter (smaller, lighter gray) instead of making headings louder.

**Failure modes:** everything bold; every heading the same size; three accent colors competing; primary action visually equal to "Cancel".

See [visual-hierarchy.md](visual-hierarchy.md) for techniques.

## 2. Consistency

**Principle:** the same thing should look and behave the same everywhere. Consistency lets users learn once and reuse that knowledge.

**Apply it:**
- **Visual consistency:** one spacing scale, one type scale, one radius set, one icon set at fixed sizes, one style per component variant.
- **Functional consistency:** the same action uses the same word and the same placement. Pick "Delete" or "Remove" and use it everywhere. Put primary actions in a consistent position, for example the right side of dialog footers.
- **External consistency:** follow platform and domain conventions: the logo links home, the cart is top-right, the destructive action is red, swiping back works on iOS. Break a convention only with a strong reason.

**Failure modes:** three slightly different grays; 13px and 14px body text on the same page; buttons with 6px, 8px and 12px radius; icons from two different libraries.

**Practical test:** `grep` the code for raw hex values and pixel numbers. Each one outside the token file is a potential inconsistency.

## 3. Contrast

**Principle:** difference creates meaning. Contrast in size, color, weight or space tells the user what is different and what matters.

**Apply it:**
- **Accessibility contrast (non-negotiable):** WCAG AA requires 4.5:1 for normal text, 3:1 for large text (24px+, or 18.66px+ bold), and 3:1 for UI component boundaries and meaningful graphics.
- **Design contrast:** make differences *clearly* different. A heading at 18px over 16px body text looks like a mistake; at 24px it looks like a decision. Weight 500 next to 400 reads as noise; 600 next to 400 reads as intent.
- Use **low contrast on purpose** for things users should be able to ignore: dividers, disabled states, tertiary metadata. Keep body text readable, though.

**Failure modes:** light-gray-on-white body text (#9ca3af on #fff is only about 2.5:1); colored text on a colored background; differences so small they look like bugs.

## 4. Simplicity

**Principle:** every element has to earn its place. Simplicity does not mean minimal decoration. It means removing everything that doesn't help the user do the job.

**Apply it:**
- For each element, ask: "What happens if I remove this?" If nothing bad happens, remove it.
- Prefer **one strong layout idea** to many small ones.
- Reduce the variety of styles: fewer colors, sizes and component variants.
- Hide advanced options behind progressive disclosure ("Advanced settings", overflow menus, drawers), but keep frequent actions visible.

**Failure modes:** decorative icons on every line; borders *and* shadows *and* background color on the same card; three ways to do the same action; dashboards showing every metric "because we have it".

## 5. Affordance

**Principle:** how an element looks should suggest how it is used. Clickable things should look clickable; static things should not.

**Apply it:**
- **Buttons** need a visible boundary (a fill or a border) and a pointer cursor, plus a hover state.
- **Links** in body text need an underline, or a distinct color plus an underline on hover. Color alone is not enough for accessibility in running text.
- **Inputs** need a visible boundary and should look editable, not like static text.
- **Draggable** items need a grip handle and a `grab` cursor.
- **Disabled** items should look inert (reduced opacity, `not-allowed` cursor), and ideally explain why they are disabled.
- **Don't fake affordances:** a card that looks clickable but isn't is a trap. A card that is clickable should be clickable across its whole area, with hover feedback.

**Failure modes:** flat text that is secretly a button; ghost buttons that are invisible until hover; placeholder text used as the label.

## 6. Feedback

**Principle:** every action deserves a visible response, proportional to its importance and fast enough to feel connected to the action.

**Apply it:**

| Situation | Feedback |
|---|---|
| Hover / press | Instant style change (background, border, translate 1px) |
| Focus via keyboard | Clear `:focus-visible` ring, 2px or more, sufficient contrast |
| Action under ~300ms | Usually no indicator needed |
| Action of 300ms–3s | Inline spinner or button loading state; disable double-submit |
| Action over 3s or a page load | Skeletons matching the layout; progress if measurable |
| Success | Inline confirmation or a toast; update the data optimistically where safe |
| Error | Inline message next to the cause, in plain language, with a way to recover |
| Destructive action | A confirmation dialog, or better, an undo toast |

**Failure modes:** buttons with no pressed or loading state; silent failures; generic "Something went wrong" with no retry; toasts for errors that belong next to a form field.

## 7. Cognitive load

**Principle:** working memory is small. Interfaces that make users remember, compare, or decode too much feel hard, even when every individual part is "simple".

**Apply it:**
- **Recognition over recall:** show options instead of making users remember them (recent items, autocomplete, visible filters).
- **Chunking:** group related information (form sections, card groups). Five to nine items per group is a reasonable maximum before you subdivide.
- **Sensible defaults:** pre-select the most common choice.
- **Hick's law:** the time to decide grows with the number of choices. Reduce visible options, and highlight a recommended one (for example on a pricing page).
- **Fitts's law:** frequent and important targets should be big and close. Put primary actions where the eye and pointer already are.
- **Plain language:** "Your card was declined", not "Error 402: payment_failed".
- **Format data for humans:** `$12.4k` in a KPI card, the full value in the tooltip; relative dates ("2h ago") with the absolute date on hover.

**Failure modes:** 15-field forms on a single screen; jargon; unlabeled icons for uncommon actions; requiring users to cross-reference two tables.

## 8. Information architecture

**Principle:** structure content so users can predict where things are. Good IA is invisible; bad IA makes beautiful UI useless.

**Apply it:**
- **Organize by user mental model, not by database or org chart.** Users think "Invoices" and "Customers", not "billing_service".
- **Keep navigation shallow:** about 5–9 top-level destinations. Group or nest beyond that.
- **Name things clearly:** nav labels should be nouns ("Projects", "Reports"), and action labels verbs ("Create project").
- **Wayfinding:** the active nav state, page titles that match nav labels, breadcrumbs for hierarchies deeper than two levels.
- **Progressive disclosure:** overview → list → detail. Dashboards summarize; detail pages explain.
- **One page, one purpose.** If a page has two unrelated primary jobs, split it.

**Failure modes:** a "Misc" or "Other" nav item; settings scattered across three places; page titles that don't match the nav item that led there.

---

## Using principles to make decisions

When you are unsure, run the decision through these questions:

1. **Does it make the primary task easier or more obvious?** (hierarchy, IA)
2. **Is it consistent with the rest of the product and with conventions?** (consistency)
3. **Can everyone perceive and operate it?** (contrast, affordance, accessibility)
4. **Does it add load without adding value?** (simplicity, cognitive load)
5. **Will users know what happened after they act?** (feedback)

Use the principles to explain decisions in your final summary. For example: "Moved 'Create invoice' to the page header as the only filled button (hierarchy, Fitts's law); demoted 'Export' to a secondary button."
