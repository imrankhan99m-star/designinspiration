# Example: Premium Landing Page for an AI Startup

> **User:** "Create a premium landing page for my AI startup."

This walkthrough shows inspiration discovery and conversion-focused layout decisions. The references are written as *illustrative descriptions*, not real links.

---

## Step 1: Understand the product

The repository is a fresh Astro project with Tailwind and no components. The README says the product is an **AI meeting-notes assistant** that joins calls, writes summaries and pushes action items to project tools.

Because a landing page depends on positioning, the agent asks three questions:

1. **"Who is the ideal customer?"** *Heads of product and engineering managers at 20–200 person startups.*
2. **"What is the primary conversion?"** *Join the waitlist (private beta).*
3. **"Do you have real social proof (logos, quotes, numbers)?"** *Not yet. About 40 beta teams, but no permission to name them.*

**Product brief:**
- Pain: meetings produce decisions that get lost; follow-ups are manual.
- Promise: every meeting ends with clear decisions and assigned action items, automatically.
- Conversion: waitlist email capture.
- Constraints: no real logos or testimonials. **Do not fabricate them.** Use credibility substitutes.
- Stack: Astro and Tailwind. Keep it static and fast, with no React needed.

## Step 2: Discover inspiration

Per the source-selection table: **Landing page → Awwwards, Godly, Land-book.**

The agent's browser tool can open public gallery pages. It browses each gallery's SaaS and AI categories and opens the live sites behind the strongest entries:

| # | Source | What it is |
|---|---|---|
| A | Godly | A dark AI product site with a large product UI hero and subtle glow |
| B | Land-book | A light, editorial SaaS page with a serif headline and real screenshots |
| C | Awwwards | A dev-tool site with an interactive hero demo and a bento feature grid |
| D | Land-book | A waitlist page for a beta product: email-first, very focused |

## Step 3: Analyze the references

**Synthesis:**

- **Common patterns:**
  - Hero = headline + one-line subhead + CTA + *real product UI*.
  - A logo strip right after the hero.
  - 3–5 feature blocks with product crops.
  - A final CTA band.
- **Distinctive moves:**
  - **A:** the product UI emerges from a soft radial glow, which gives premium depth without clutter.
  - **C:** the bento grid with *varied* tile sizes; the hero demo shows the product working.
  - **D:** the email field *inside* the hero, so conversion takes one step.
- **Conversion observations:**
  - The strongest pages repeat one CTA 3–4 times.
  - Microcopy under the CTA reduces risk ("Free during beta").
- **Pitfalls:**
  - A's gray body text on near-black is low contrast.
  - C's hero animation is heavy, so it would hurt LCP.

## Step 4: Define the visual direction

The agent offers two directions in one short message and recommends the first:

1. **Dark technical** (recommended): fits the AI category and makes the product UI glow; it differentiates through restraint (no rainbow gradients).
2. **Light editorial:** a serif display font, warm off-white; calmer and more "premium SaaS".

The user picks option 1.

```markdown
## Design direction
Personality: precise, calm, quietly premium
Style: dark technical: near-black canvas, one violet accent, soft radial glow behind product visuals only
Color: bg #0a0a0b · surface #141416 · border white/8% · text #fafafa · muted #a1a1aa (7.8:1)
       accent violet-500 #8b5cf6 for glow/details; CTA = white button with near-black text (max contrast)
Type: Inter Display-style headline via Inter variable (600, -0.03em) · body Inter 16–18 · mono for timestamps
Scale: 14/16/18/20/24/36/48/64 (hero clamp 40→64)
Spacing: sections py-24 (desktop) / py-16 (mobile) · container max-w-6xl
Radius: 10 buttons/inputs · 16 cards · 20 product frame
Motion: fade+8px rise on scroll, 400ms ease-out, stagger 60ms; disabled with prefers-reduced-motion
```

**Why a white CTA button instead of a violet one:** on a dark canvas, a white button has the highest contrast and is unmistakably the primary action. Violet is kept for atmosphere, so the CTA doesn't compete with the glow.

## Page structure and conversion decisions

| Section | Decision | Rationale |
|---|---|---|
| Nav | Logo · Product · How it works · FAQ · **[Join waitlist]** | Four links at most; the CTA is always visible |
| Hero | "Every meeting ends with decisions, owners, and next steps." + subhead + **inline email field + button** + "Free during beta · No credit card" | Outcome headline; one-step conversion (from D) |
| Product visual | A meeting-summary UI in a frame, glow behind it | Shows the product; premium depth (from A) |
| Credibility strip | "In private beta with 40+ product teams" | **True, and stated without naming the teams.** No fake logos |
| Problem | Three short pain statements in the customer's words | Builds recognition before features |
| Features (bento) | One large tile (live summary) + 3 medium tiles (action items → Linear/Jira, searchable history, privacy controls) | Varied sizes by importance (from C) |
| How it works | Connect calendar → Joins meetings → Summary in 2 min | Reduces "is it hard to set up?" anxiety |
| Security | SOC 2 *roadmap* (worded honestly), data retention controls, no training on customer data (if true; flagged for the user to confirm) | A primary objection for B2B AI |
| FAQ | Six questions: pricing after beta, supported platforms, privacy, integrations, recording consent, languages | Objection handling |
| Final CTA | "Stop losing decisions in meetings." + email field | Restates the value; the same CTA |
| Footer | Product · Company · Legal; privacy and terms links | Standard |

**What the agent deliberately leaves out:**
- Testimonials. There are none yet.
- Pricing. The product is in beta.

Instead, a short **placeholder note in the summary** tells the user where to add them later.

## Step 5: Implement

```text
src/styles/global.css        # tokens (CSS variables), base type, reduced-motion handling
src/layouts/Base.astro       # head, fonts (self-hosted Inter variable), skip link
src/components/Nav.astro
src/components/Hero.astro          # inline waitlist form (posts to existing /api/waitlist)
src/components/ProductFrame.astro  # framed screenshot + CSS radial glow
src/components/Bento.astro
src/components/Steps.astro
src/components/Faq.astro           # native <details>/<summary>, styled
src/components/CtaBand.astro
src/components/Footer.astro
src/pages/index.astro
```

**Implementation notes:**
- The product screenshot is an original UI mock built in HTML/CSS with realistic, invented meeting content ("Q3 roadmap sync"), clearly product-demo data. No stock imagery.
- The hero image has explicit dimensions, `fetchpriority="high"`, and AVIF/WebP sources. There are no animation libraries; scroll reveal uses `IntersectionObserver` in about 20 lines.
- The form has a visible label (visually hidden but present for screen readers), `type="email"`, `autocomplete="email"`, and inline success and error states.

## Step 6: Visual quality review

Screenshots at 1440 and 390, plus a Lighthouse run:

| Found | Fix |
|---|---|
| The hero headline wrapped with a one-word orphan on desktop | `text-wrap: balance` |
| Muted text on the bento tiles (`#71717a` on `#141416`) measured about 3.8:1 | Switched to `#a1a1aa` (about 7.2:1) |
| Mobile: the email input and button cramped side by side | Stack below `sm`; both full width, 48px tall |
| Lighthouse flagged the FAQ chevron icon with no accessible name | Marked it decorative (`aria-hidden`), since the summary text is the label |
| Glow banding was visible on some displays | Added a subtle noise overlay at 3% opacity |

## Step 7: Final summary (excerpt)

```markdown
**Design direction:** Dark, technical, quietly premium. Near-black canvas, white primary CTA,
violet used only as atmosphere around product visuals.

**References:** 4 live sites found via Godly, Land-book, Awwwards (URLs listed). Used for structure and
patterns only; no layouts, copy, or assets copied.

**Conversion decisions:** one goal (waitlist) repeated 3×; inline email in hero; risk-reducing microcopy;
honest credibility line instead of fabricated logos/testimonials.

**Needs your input:**
- Confirm the "we never train on your data" claim before launch.
- Add real testimonials/logos when you have permission; slots are marked in Bento.astro and index.astro.

**Verification:** Screenshots at 1440×900 and 390×844 reviewed; Lighthouse accessibility issues fixed.
```
