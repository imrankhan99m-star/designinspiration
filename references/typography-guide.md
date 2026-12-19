# Typography Guide

In most product UI, typography *is* the design. A well-set type system makes even a plain interface look professional. A sloppy one makes polished components look amateur.

## Contents

1. [Choosing typefaces](#choosing-typefaces)
2. [Font pairing](#font-pairing)
3. [Type scale](#type-scale)
4. [Weight selection](#weight-selection)
5. [Line height](#line-height)
6. [Letter spacing](#letter-spacing)
7. [Readability](#readability)
8. [SaaS typography systems](#saas-typography-systems)
9. [Implementation](#implementation)
10. [Common mistakes](#common-mistakes)

---

## Choosing typefaces

**Start with what the project already uses.** If the brand defines fonts, use them.

For new projects, choose by personality and job. These are open-source or freely licensed families, widely available through Google Fonts or Fontsource. Check each license before shipping.

| Personality | UI / body options | Display options |
|---|---|---|
| Neutral, product-focused | Inter, Geist, IBM Plex Sans, Source Sans 3 | Same family, tighter tracking |
| Friendly, approachable | Nunito Sans, Plus Jakarta Sans, DM Sans, Figtree | Same family, or Fraunces for warmth |
| Technical, developer | Geist, IBM Plex Sans, JetBrains Mono / Geist Mono for code | Space Grotesk |
| Editorial, premium | Inter or Source Sans 3 for body | Fraunces, Playfair Display, Instrument Serif, Newsreader |
| Bold, startup | Manrope, Plus Jakarta Sans, Outfit | Same family at 700–800, or Clash-style geometric display fonts (check the license) |
| Fintech, trust | Inter, IBM Plex Sans, Public Sans | Same family; tabular numbers matter more than the display font |

**Requirements for a UI font:**
- Multiple weights (at least 400, 500 and 600).
- **Tabular figures** (`font-variant-numeric: tabular-nums`) for data.
- Good legibility at 12–14px: open apertures, clear differences between `Il1` and `O0`.
- Language coverage for your users.
- Variable font versions are preferable: one file, every weight.

**System font stack:** a respectable zero-cost choice for apps that should feel native:
```css
font-family: ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
```

## Font pairing

**Default: one family.** A single good sans in 3–4 weights covers 90% of product UI. One family is the safest way to look professional.

**Two families, when you want character:**
- Display serif plus a sans body (editorial, premium marketing).
- A sans for the UI plus a mono for code, IDs and numbers (developer tools).
- A geometric display sans plus a neutral sans body (startup marketing).

**Pairing rules:**
- **Contrast, not conflict.** Pair fonts that differ clearly in classification (serif and sans), not two similar sans fonts that look almost the same.
- **Match x-height and proportions** roughly so they sit comfortably together on one line.
- **Give each font a job.** Display font for headings above about 24px only; body font for everything else. Never use the display font for buttons, labels or table text.
- **Three families at most**, counting mono. Two is better.

## Type scale

Use a **modular scale**: each size is the previous one multiplied by a ratio. Then round to whole pixels.

| Ratio | Name | Best for |
|---|---|---|
| 1.125 | Major second | Dense apps, data-heavy dashboards |
| 1.2 | Minor third | Most SaaS apps |
| 1.25 | Major third | Apps with marketing feel, documentation |
| 1.333 | Perfect fourth | Landing pages |
| 1.5+ | Perfect fifth and up | Editorial, expressive marketing heroes |

**Recommended product UI scale** (a pragmatic, Tailwind-compatible set):

| Token | Size / line height | Use |
|---|---|---|
| `text-xs` | 12 / 16 | Captions, badges, table meta |
| `text-sm` | 14 / 20 | **Default UI text**: tables, forms, buttons, nav |
| `text-base` | 16 / 24 | Body copy, longer descriptions |
| `text-lg` | 18 / 28 | Card titles in airy layouts, lead text |
| `text-xl` | 20 / 28 | Section headers |
| `text-2xl` | 24 / 32 | Page titles (app) |
| `text-3xl` | 30 / 36 | Page titles (spacious app), KPI numbers |
| `text-4xl`+ | 36–72 | Marketing headlines only |

**Limit the sizes on one screen to about five or six.** More than that reads as inconsistency.

**Fluid type for marketing** with `clamp()`:
```css
h1 { font-size: clamp(2.25rem, 1.5rem + 3vw, 4.5rem); }
```

## Weight selection

| Weight | Use |
|---|---|
| 400 Regular | Body, table cells, descriptions |
| 500 Medium | Buttons, nav items, labels, emphasized table cells |
| 600 Semibold | Headings, card titles, KPI values |
| 700 Bold | Marketing headlines, rare strong emphasis |
| 300 Light and below | Avoid in UI. Only for large display text, and only if contrast stays high |

**Rules:**
- Use **two or three weights** per screen. 400 + 600 is the classic pair; 400 + 500 + 600 is a good maximum.
- Contrast between levels should be obvious: 400 against 600, not 400 against 500.
- Don't use bold for long passages. Emphasize with weight *or* color, not both.
- On dark backgrounds, text looks heavier. Consider stepping down one weight, and use font smoothing (`-webkit-font-smoothing: antialiased`) on macOS.

## Line height

Line height should **decrease as font size increases**.

| Text | Line height |
|---|---|
| Body (14–18px) | 1.5–1.7 |
| UI labels, buttons, single lines | 1.25–1.4 (or a fixed line height matching the component height) |
| Headings 20–32px | 1.2–1.3 |
| Display 40px+ | 1.0–1.15 |
| All-caps labels | 1.2–1.4 |

Long-form reading text (docs, blog) benefits from 1.6–1.75. Dense tables can go to about 1.3 when vertical space is precious.

Use unitless line heights in CSS (`line-height: 1.5`) so they scale with font size, or fixed pixel line heights from the scale above. Keep the method consistent.

## Letter spacing

| Text | Tracking |
|---|---|
| Body 14–16px | 0 (default) |
| Small text 11–12px | 0 to +0.01em |
| Headings 24–40px | −0.01 to −0.02em |
| Display 48px+ | −0.02 to −0.04em |
| ALL-CAPS labels / overlines | +0.04 to +0.1em |

Large text looks loose at default tracking, so tighten it slightly. All-caps text looks cramped, so loosen it. **Never track lowercase body text out**, because it hurts readability.

## Readability

- **Line length:** 45–75 characters per line for body copy (`max-width: 65ch` is a good default). Long lines tire the eye; short lines break the reading rhythm.
- **Minimum sizes:** 16px for long-form body text, 14px for dense UI text, 12px for metadata and captions. Nothing smaller than 11px, and only uppercase labels at 11px.
- **Contrast:** primary text at least 4.5:1, ideally near 12:1 or more for primary text on a light background. Secondary text should still be at least 4.5:1. See [color-systems.md](color-systems.md).
- **Alignment:** left-align body text. Center only short blocks (heroes, empty states, 1–3 lines). Avoid justified text on the web.
- **Paragraph spacing:** around 0.75–1em between paragraphs, not double line breaks.
- **Numbers:** use `tabular-nums` in tables, KPIs, timers, prices and any column of figures. Right-align numeric columns.
- **Truncation:** truncate with an ellipsis plus a tooltip or title holding the full value. Never truncate the information users need to tell items apart (for example, the end of file names that share a prefix). Use middle truncation where that applies.

## SaaS typography systems

A complete, minimal system for a typical SaaS app:

```text
Family:     Inter (variable), tabular-nums for data; JetBrains Mono for code/IDs
Base:       14px UI text, 16px for prose
Scale:      12 · 14 · 16 · 18 · 20 · 24 · 30   (minor-third-ish, rounded)
Weights:    400 body · 500 UI controls/labels · 600 headings & numbers
Leading:    12/16 · 14/20 · 16/24 · 18/28 · 20/28 · 24/32 · 30/36
Tracking:   -0.01em ≥ 20px · -0.02em ≥ 30px · +0.06em uppercase overlines
Colors:     foreground (primary text) · muted-foreground (secondary) · subtle (tertiary/disabled)
```

**Semantic roles** (define these as classes or components, not ad-hoc utilities everywhere):

| Role | Spec |
|---|---|
| `page-title` | 24/32, 600, tracking −0.01em |
| `section-title` | 18/28 or 16/24, 600 |
| `card-title` | 14/20 or 16/24, 600 |
| `body` | 14/20 or 16/24, 400 |
| `label` | 14/20, 500 |
| `caption` | 12/16, 400, muted |
| `overline` | 12/16, 600, uppercase, +0.06em, muted |
| `kpi-value` | 24–32, 600, tabular-nums, tracking −0.02em |
| `code` | 13/20 mono |

## Implementation

**Tailwind v4 (CSS-first config):**
```css
@import "tailwindcss";
@theme {
  --font-sans: "Inter Variable", ui-sans-serif, system-ui, sans-serif;
  --font-mono: "JetBrains Mono Variable", ui-monospace, monospace;
}
```

**Tailwind v3:** set `theme.extend.fontFamily.sans` in `tailwind.config.js`.

**Next.js:** use `next/font` (`next/font/google` or `next/font/local`) to self-host and avoid layout shift. Expose the font as a CSS variable and reference it in the theme.

**Plain CSS:** self-host fonts with `@font-face` and `font-display: swap`, or use a package such as Fontsource.

**Global defaults worth setting:**
```css
body { font-feature-settings: "cv11", "ss01"; /* optional Inter alternates */ text-rendering: optimizeLegibility; -webkit-font-smoothing: antialiased; }
.tabular { font-variant-numeric: tabular-nums; }
```

## Common mistakes

- Too many sizes: 13, 14, 15 and 16 on one screen. Snap to the scale.
- Headings barely larger than body text.
- Light gray body text that fails contrast.
- Display or serif fonts used for small UI text.
- Centered multi-line paragraphs.
- Proportional figures in tables, so the columns wobble.
- Missing `max-width` on prose, so lines run 150 or more characters on wide screens.
- ALL CAPS for long labels or buttons, which hurts scanning.
- Loading 6 or more font files. Use variable fonts and subset them.
