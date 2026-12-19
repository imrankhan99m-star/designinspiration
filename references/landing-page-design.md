# Landing Page Design

A landing page has one job: move a specific visitor to one action. Every section should either build desire, build trust, or remove an objection. Beautiful pages that don't convert are failed pages.

## Contents

1. [Page structure](#page-structure)
2. [Navigation bar](#navigation-bar)
3. [Hero sections](#hero-sections)
4. [Headlines and copy](#headlines-and-copy)
5. [Calls to action](#calls-to-action)
6. [Social proof](#social-proof)
7. [Feature sections](#feature-sections)
8. [Pricing sections](#pricing-sections)
9. [Testimonials](#testimonials)
10. [FAQs](#faqs)
11. [Final CTA and footer](#final-cta-and-footer)
12. [Visual style and polish](#visual-style-and-polish)
13. [Performance and accessibility](#performance-and-accessibility)

---

## Page structure

A proven order for SaaS and startup pages. Adapt it, but have a reason for every change:

```text
1. Nav                — logo, 3–5 links, primary CTA
2. Hero               — headline, subhead, CTA(s), product visual
3. Social proof strip — logos or a credible metric
4. Problem / "why"    — optional: the pain, in the customer's words
5. Features           — 3–6 benefits, then deeper feature blocks
6. How it works       — 3 steps (optional, good for new categories)
7. Testimonials       — specific, attributed
8. Pricing            — or a link to the pricing page
9. FAQ                — objection handling
10. Final CTA         — restate the value + CTA
11. Footer
```

**Rhythm:** alternate the section density and background (white, subtle gray, white, a dark feature band) so the page doesn't read as one endless block. Section padding: `py-16 md:py-24` (64/96px), with consistent container widths (about 1120–1280px).

## Navigation bar

- Height 56–72px. Logo on the left, links in the center or left, CTA on the right.
- **3–5 links** at most (Product, Pricing, Docs, Customers, Blog). More links means more ways to leave.
- **One primary button** ("Start free" or "Get a demo") and an optional text link ("Sign in").
- A sticky nav gains a background and border (or blur) after scrolling.
- Mobile: logo, CTA, and a hamburger that opens a full-height sheet with large tap targets.

## Hero sections

The hero has about 5 seconds to answer: **What is it? Who is it for? Why should I care? What do I do next?**

**Anatomy:**
- **Eyebrow / announcement pill (optional):** "New: AI summaries →". Small, links to news.
- **Headline:** 40–72px (fluid), weight 600–700, tracking −0.02em, max about 12 words, wrapped to 2–3 lines.
- **Subheadline:** 18–20px, muted, max-width about 560–640px, 1–2 sentences on *how* and *for whom*.
- **CTAs:** a primary button plus an optional secondary button ("Watch demo", "See pricing").
- **Microcopy under the CTA:** "No credit card required · Free for up to 3 users", to reduce risk.
- **Visual:** a real product screenshot or UI mock (the most convincing option for SaaS), a short product video, or an interactive demo. Abstract 3D blobs say nothing about the product.

**Hero layouts:**

| Layout | When |
|---|---|
| Centered text + product screenshot below | SaaS products with a strong UI; the most common and reliable choice |
| Split: text left, visual right | When the visual is portrait-ish or illustrative; good on wide screens |
| Text only, huge typography | Brand-forward, editorial, or when there is no product UI yet |
| Interactive hero (live input, demo) | AI and dev tools where trying it *is* the pitch |

**Polish details:** a subtle background (a soft radial gradient, a faint grid, a noise texture) behind the screenshot; the screenshot in a browser or device frame with a large radius, a border and a soft shadow; a slight perspective tilt only if it suits the brand.

## Headlines and copy

**Headline formulas:**
- **Outcome:** "Close your books in hours, not weeks."
- **Category + differentiator:** "The issue tracker built for speed."
- **For whom + what:** "Analytics for teams who hate dashboards."
- **Problem reversal:** "Stop chasing invoices."

**Rules:**
- **Specific beats clever.** "Ship docs your users actually read" beats "Reimagine knowledge."
- **Benefits over features** in headlines; features in the supporting copy.
- Cut empty phrases: "revolutionize", "next-generation", "seamless", "all-in-one platform", "unlock the power of". These are the hallmarks of generic AI copy.
- Use the customer's vocabulary. If they say "invoices", don't say "billing artifacts".
- **Never invent facts:** no fake customer counts, fake ratings, or fake logos. Use placeholders clearly marked for the user to replace (for example `[Customer logo]`, `[X] teams`), or omit the element.

## Calls to action

- **One primary conversion goal** for the whole page. Repeat the same CTA in the nav, the hero, after key sections, and at the end.
- **Label it with the outcome and a low commitment:** "Start free", "Get started free", "Book a 15-min demo". Avoid "Submit" and "Learn more" as primary CTAs.
- **Visual weight:** the highest-contrast element on the screen. A solid accent fill, height 44–52px for hero CTAs, 16px text, weight 600.
- The **secondary CTA** is visually subordinate (an outline, a ghost, or a text link with an arrow).
- **Reduce friction near the CTA:** the trial terms, "no credit card", a security note, an email field inline if the conversion is a sign-up.
- Hover and focus states are mandatory. A subtle arrow nudge on hover adds polish.

## Social proof

Ordered by persuasive strength (generally):

1. **Specific testimonials with outcomes:** name, role, company, photo, a measurable result.
2. **Case-study metrics:** "Acme cut onboarding time by 40%" (with permission, and real).
3. **Customer logos:** 5–8 grayscale or monochrome logos in a row, labeled "Trusted by teams at".
4. **Aggregate numbers:** "10,000+ teams". **Only if true.**
5. **Ratings and awards:** G2, Product Hunt badges, if earned.
6. **Community proof:** GitHub stars, Discord members, for dev tools, and only real numbers.

**Design:** logos are monochrome at reduced opacity (about 50–70%) so they don't compete with the CTA. Normalize the logo heights by optical size, not by pixel height.

**For early-stage products with no proof:** use founder credibility, a transparent roadmap, open source, a free tier, or a "Built by ex-X engineers" line, and only if true. Never fabricate proof.

## Feature sections

**Patterns:**

| Pattern | Use |
|---|---|
| **3-column benefit grid** (icon, title, 2-line text) | A quick overview of 3–6 benefits. Easy to make generic, so use specific copy and consistent, subtle icons |
| **Alternating feature rows** (text + visual, zig-zag) | 2–4 key features, each with a real product visual |
| **Bento grid** (mixed-size cards with visuals) | Modern, visual products with many capabilities. Vary the card sizes by importance |
| **Tabbed / interactive showcase** | Several workflows sharing one visual area |
| **Comparison table** (us vs. the old way) | Replacing an incumbent or a manual process |

**Making features compelling:**
- Each feature: a **benefit headline** ("Find anything in milliseconds") plus a **feature explanation** ("Full-text search across every doc, ticket and comment.") plus a **proof visual** (a real UI crop).
- Prefer **product UI crops** to generic icons. Show the feature.
- Bento grids: one large hero tile, several medium ones, consistent gaps (16–24px), a consistent radius (16–24px for marketing), and subtle borders. Don't fill every tile with a gradient.

## Pricing sections

- **2–4 tiers.** Highlight the recommended one (a "Most popular" badge, a primary border or tinted background, a solid CTA). The others get outline CTAs.
- **Tier anatomy:** name → one-line "for whom" → price (large, tabular figures) with the billing period → CTA → a feature list with checkmarks, starting with "Everything in X, plus:".
- **Monthly / annual toggle** with the savings shown ("Save 20%"). Make it obvious which mode is active.
- Align the tiers' feature lists so they can be compared. Keep the lists short (5–8 items) and link to a full comparison table below.
- **Enterprise:** "Custom" pricing with a "Contact sales" CTA.
- Address **pricing anxieties** nearby: the cancellation policy, the free trial, and refunds (if real).
- Mobile: stack the tiers with the recommended one first, or use a horizontal snap scroll.

## Testimonials

- **Specific beats generic.** "We replaced three tools and saved 6 hours a week on reporting" beats "Great product!"
- Always attribute: a photo, name, role and company. Anonymous quotes carry little weight.
- **Layouts:** a single large featured quote (most impact), a 2–3 column grid, or a masonry "wall of love" for many short quotes.
- Typography: the quote at 18–24px for featured quotes, 15–16px in grids; the attribution muted and smaller.
- **Never invent testimonials.** If the user has none, leave a clearly marked placeholder or omit the section, and say so in your summary.

## FAQs

- 5–10 questions that **handle real objections**: pricing, security, data ownership, integrations, switching cost, support, cancellation.
- **Accordion** (a native `<details>`/`<summary>` element, or an accessible disclosure component) or a two-column list. Accordions should be keyboard accessible and announce their expanded state.
- Keep the answers short (2–4 sentences), and link out for details.
- A "Still have questions? Contact us" line at the end.

## Final CTA and footer

**Final CTA band:** a contrasting background (dark, or a subtle primary tint), a restated headline ("Ready to ship faster?"), the same primary CTA, and the risk-reducer microcopy.

**Footer:**
- Columns: Product, Company, Resources, Legal (3–5 links each), plus the logo and a short tagline.
- Small type (13–14px) in muted colors, with plenty of padding.
- Social icons with accessible labels, the copyright, and links to the privacy policy and terms.
- An optional newsletter field, if the product has a newsletter.

## Visual style and polish

**Directions that read as premium:**
- **Restrained light:** white or warm off-white, near-black type, one confident accent, real product screenshots.
- **Dark technical:** a near-black background, subtle gradients or glows behind key visuals, crisp borders (white at 8–10% opacity), a mono accent font for details. Popular for AI and dev tools. Keep the body text contrast high.
- **Editorial:** a large serif display font, generous whitespace, an asymmetric layout, minimal color.
- **Playful:** rounded shapes, brighter accent colors, custom illustrations (original or properly licensed), springy motion.

**Polish details that separate good from generic:**
- Tight tracking on large headlines; balanced line breaks (`text-wrap: balance`).
- Consistent radius and border treatment for every card and screenshot.
- Real, specific copy and realistic product data in screenshots.
- Subtle motion: fade or slide-up on scroll (8–16px, 300–500ms, eased), staggered children. Respect `prefers-reduced-motion`.
- Custom focus styles that match the brand.

**Avoid:**
- Gradient text on every heading.
- Random floating 3D shapes and stock illustrations unrelated to the product.
- Identical icon-title-text cards repeated across three sections.
- Purple-blue gradient backgrounds with no brand reason.
- Autoplay video with sound; carousels for key content.

## Performance and accessibility

- **Largest Contentful Paint:** optimize the hero image or screenshot (modern formats such as AVIF/WebP, correct `sizes`, priority loading, explicit width and height to prevent layout shift).
- Self-host fonts or use `next/font`; limit the font files.
- Heavy animation libraries are rarely needed. CSS transitions and the `IntersectionObserver` cover most cases.
- **Semantic structure:** one `h1` (the hero headline), sections with `h2`s, landmark elements (`header`, `nav`, `main`, `footer`).
- Alt text for meaningful images; empty `alt=""` for decorative ones.
- Color contrast on gradient and image backgrounds: check the *worst* point behind the text.
- Accessible accordions, toggles and carousels, if used.
