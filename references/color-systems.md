# Color Systems

Professional palettes are mostly **neutral**. Color is reserved for meaning: brand, actions, status and data. Most "AI-generated" UIs look generic because color is used decoratively and without a system.

## Contents

1. [Anatomy of a UI palette](#anatomy-of-a-ui-palette)
2. [Primary colors](#primary-colors)
3. [Secondary and accent colors](#secondary-and-accent-colors)
4. [Neutrals and surface colors](#neutrals-and-surface-colors)
5. [Semantic colors](#semantic-colors)
6. [Dark mode](#dark-mode)
7. [Contrast and accessibility](#contrast-and-accessibility)
8. [Color token architecture](#color-token-architecture)
9. [Data visualization colors](#data-visualization-colors)
10. [Common mistakes](#common-mistakes)

---

## Anatomy of a UI palette

| Group | Typical share of the screen | Purpose |
|---|---|---|
| Neutrals (backgrounds, surfaces, borders, text) | ~85–95% | Structure and readability |
| Primary (brand / action) | ~3–10% | Primary buttons, links, active and selected states, focus |
| Semantic (success, warning, danger, info) | Contextual | Status and feedback only |
| Data visualization | In charts only | Encoding categories and values |

A useful split is the **60-30-10 rule**: roughly 60% dominant neutral, 30% secondary neutral or surface, and 10% accent. Treat it as a gut check, not a law.

## Primary colors

**Choosing the primary color:**
- Start from the brand if there is one. Otherwise, pick by personality:
  - Blue / indigo: trust, stability (fintech, B2B)
  - Violet: creativity, AI, premium
  - Green / teal: growth, money, health, sustainability
  - Orange / amber: energy, friendliness
  - Red / rose: passion, urgency (careful: it clashes with the danger color)
  - Near-black (monochrome): luxury, editorial, developer tools
- **Avoid defaulting to pure framework blue** (Tailwind `blue-500`, `#3b82f6`) without thought. It is the most common tell of an undesigned UI. Shift the hue, adjust saturation, or use a deeper shade (indigo-600, blue-700) to feel more considered.
- Check that the primary color is usable **as a button background with white text at 4.5:1 or more**. Many mid-tones fail this check. For example, white on `#3b82f6` is about 3.7:1 and fails; white on `#2563eb` is about 5.2:1 and passes.

**Generate a ramp** from 50 (lightest) to 950 (darkest), with 11 steps like Tailwind. Use these steps:
- **600** (or 500, if contrast allows) for the default primary background.
- **700** for the hover state.
- **50–100** for subtle backgrounds, such as selected rows and info callouts.
- **200–300** for borders on primary-tinted elements and focus rings, at around 40–50% opacity.
- **600–700** for primary text and links on white.

**Use OKLCH for ramps** when possible. It is perceptually uniform, so equal lightness steps look equal across hues. Tailwind v4 defines its palette in OKLCH.

## Secondary and accent colors

- **Most products do not need a separate secondary brand color.** "Secondary" actions use neutral styles (outline or gray fill).
- If you add an accent, give it a **specific job** (highlights, "new" badges, upgrade prompts, illustrations) and use it sparingly.
- Choose the accent from color harmony relative to the primary: analogous (neighboring hues, calm) or complementary (opposite hues, energetic but harder to balance).
- **Never use more than one accent color as button backgrounds** in the same product.

## Neutrals and surface colors

Neutrals carry the design. Choose their **temperature** on purpose:

| Neutral family | Feel | Pairs with |
|---|---|---|
| Slate (blue-gray) | Cool, techy, crisp | Blue, indigo, violet, cyan |
| Gray / Zinc | Balanced, modern | Anything; zinc is slightly cool |
| Neutral | Pure, editorial | Monochrome, bold accents |
| Stone (warm gray) | Warm, human, premium | Orange, amber, green, rose |

**Surface layers (light mode):**

| Token | Example | Use |
|---|---|---|
| `background` | `#ffffff` or `#fafafa` | Page canvas |
| `surface` / `card` | `#ffffff` | Cards and panels (on an off-white canvas) |
| `surface-subtle` / `muted` | `#f4f4f5` | Table headers, hover rows, secondary fills |
| `surface-raised` / `popover` | `#ffffff` plus a shadow | Menus, popovers, dialogs |
| `border` | `#e4e4e7` | Dividers, card and input borders |
| `border-strong` | `#d4d4d8` | Input borders, if they need more definition |
| `foreground` | `#09090b` to `#18181b` | Primary text |
| `muted-foreground` | `#71717a` | Secondary text (4.8:1 on white) |

**Tip:** an off-white canvas (`#fafafa` / zinc-50) with white cards gives subtle depth without shadows. This is the most common pattern in polished SaaS UIs.

**Borders vs shadows:** in light mode, hairline borders (1px, about 8–12% black) feel precise and modern. Shadows feel softer and more tactile. Choose one as the main way of separating surfaces.

## Semantic colors

Every semantic color needs **at least three tokens**: a solid (icons and buttons), a subtle background, and foreground text that is readable on that background.

| Meaning | Hue | Solid | Subtle bg | Text on subtle |
|---|---|---|---|---|
| Success | Green / emerald | green-600 | green-50 | green-700 / 800 |
| Warning | Amber / yellow | amber-500 | amber-50 | amber-800 |
| Danger / error | Red | red-600 | red-50 | red-700 |
| Info | Blue / sky | blue-600 | blue-50 | blue-700 |

**Rules:**
- **Never communicate meaning by color alone.** Pair it with an icon, a label, or a +/− sign. About 8% of men have some form of color vision deficiency.
- Amber and yellow fail contrast as text on white. Use the 700–800 shades for text, or put the text on a dark surface.
- Keep the semantic hues distinct from the primary. If the brand is red, choose a different red for danger, or lean on icons and labels.
- In finance, green/red for gains and losses is a cultural convention, not a universal one (in some East Asian markets, red means up). Always show the sign and the direction arrow.

## Dark mode

Dark mode is **not** inverted light mode.

- **Background:** avoid pure `#000` for app UI. Use a very dark neutral (`#09090b` to `#18181b`, or a tinted dark such as `#0b0d12`). Pure black is acceptable for OLED-focused mobile designs.
- **Elevation through lightness:** higher surfaces are *lighter*, because shadows are barely visible on dark backgrounds. For example, canvas `#09090b`, card `#18181b`, popover `#27272a`.
- **Text:** primary near `#fafafa`, not pure white on pure black, which causes halation. Secondary text around `#a1a1aa`, which is 7.8:1 on `#09090b`.
- **Borders:** low-contrast, `rgba(255,255,255,0.08–0.12)`.
- **Desaturate and lighten colors:** the 600 shade used in light mode often looks too heavy on dark. Use 400–500 for text and icons, and keep fills at 500–600 if they still pass contrast with their text.
- **Charts:** recheck every series color against the dark background.
- **Implementation:** a `.dark` class or a `[data-theme="dark"]` attribute that swaps the CSS variables, and `color-scheme: dark` so native controls match. Respect `prefers-color-scheme` as the default, and persist the user's choice.

## Contrast and accessibility

**WCAG 2.x AA targets:**

| Element | Minimum ratio |
|---|---|
| Body text (under 24px, or under 18.66px bold) | 4.5:1 |
| Large text (24px+, or 18.66px+ bold) | 3:1 |
| UI component boundaries (input borders, toggles), focus indicators, meaningful icons and chart marks | 3:1 against adjacent colors |
| Disabled controls, decorative elements | No requirement (but keep them recognizable) |

AAA is 7:1 for body text. It is a good target for primary text.

**Useful reference values (on white `#ffffff`):**

| Color | Ratio | Verdict |
|---|---|---|
| `#09090b` zinc-950 | ~19.9:1 | Primary text |
| `#3f3f46` zinc-700 | ~10.4:1 | Strong secondary text |
| `#52525b` zinc-600 | ~7.7:1 | Secondary text (AAA) |
| `#71717a` zinc-500 | ~4.8:1 | Muted text (AA, the lowest safe gray) |
| `#a1a1aa` zinc-400 | ~2.6:1 | Placeholder or disabled only, never content |
| `#2563eb` blue-600 | ~5.2:1 | Links, primary buttons with white text |
| `#3b82f6` blue-500 | ~3.7:1 | Large text or icons only |

**Verify contrast with tools, not your eyes:** browser DevTools (the contrast ratio in the color picker), axe or Lighthouse, or a quick script:

```js
// WCAG relative luminance contrast: contrast('#71717a', '#ffffff') -> 4.83
const lum = h => { const c = h.match(/\w\w/g).map(x => parseInt(x, 16) / 255).map(v => v <= 0.03928 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4); return 0.2126 * c[0] + 0.7152 * c[1] + 0.0722 * c[2]; };
const contrast = (a, b) => { const [x, y] = [lum(a), lum(b)].sort((m, n) => n - m); return +((x + 0.05) / (y + 0.05)).toFixed(2); };
```

## Color token architecture

Use **three layers** of tokens:

1. **Primitive (palette) tokens:** raw values with no meaning. `--blue-600`, `--zinc-200`.
2. **Semantic (alias) tokens:** meaning, theme-aware. `--color-primary`, `--color-background`, `--color-border`, `--color-danger`. **Components use only these.**
3. **Component tokens (optional):** for complex design systems. `--button-primary-bg`, `--sidebar-bg`.

Dark mode changes only the semantic layer. Components never change.

**Example (CSS variables, shadcn/ui-compatible naming):**

```css
:root {
  --background: oklch(0.985 0 0);
  --foreground: oklch(0.145 0 0);
  --card: oklch(1 0 0);
  --card-foreground: oklch(0.145 0 0);
  --muted: oklch(0.967 0.001 286);
  --muted-foreground: oklch(0.552 0.016 286);
  --border: oklch(0.92 0.004 286);
  --input: oklch(0.92 0.004 286);
  --primary: oklch(0.511 0.262 277);       /* indigo-ish */
  --primary-foreground: oklch(0.985 0 0);
  --ring: oklch(0.511 0.262 277 / 0.4);
  --destructive: oklch(0.577 0.245 27);
  --success: oklch(0.6 0.15 155);
  --warning: oklch(0.77 0.16 70);
  --radius: 0.625rem;
}
.dark {
  --background: oklch(0.145 0 0);
  --foreground: oklch(0.985 0 0);
  --card: oklch(0.205 0 0);
  --card-foreground: oklch(0.985 0 0);
  --muted: oklch(0.269 0 0);
  --muted-foreground: oklch(0.708 0 0);
  --border: oklch(1 0 0 / 10%);
  --input: oklch(1 0 0 / 15%);
  --primary: oklch(0.62 0.2 277);
  --primary-foreground: oklch(0.985 0 0);
}
```

**Tailwind v4:** map the variables in `@theme inline { --color-primary: var(--primary); ... }` so you can write `bg-primary` and `text-muted-foreground`. **Tailwind v3:** map them in `theme.extend.colors`.

**Naming rules:**
- Name by role, not by appearance: `--danger`, not `--red`.
- Pair every background token with a matching foreground token (`--primary` / `--primary-foreground`).
- Don't create a token for every one-off. If a value is used only once, question the design first.

## Data visualization colors

- **Categorical:** up to about 6–8 distinct hues of similar lightness and saturation. Beyond that, group the extras into "Other".
- **Sequential:** a single-hue light-to-dark ramp for magnitude (heatmaps).
- **Diverging:** two hues with a neutral midpoint, for values around a baseline (profit/loss, above/below target).
- **Highlight strategy:** gray out everything except the series that matters. This is often more effective than rainbow palettes.
- Make sure series can be told apart without color (labels, patterns, direct labeling, or tooltips). Check them in both themes.
- The brand primary is usually the first series color.

## Common mistakes

- Defaulting to framework blue and default gray with no considered temperature.
- Gradients everywhere: on buttons, text, backgrounds and borders at the same time.
- A different color for every card or icon "to make it lively".
- Muted text below 4.5:1, usually `#9ca3af` or lighter on white.
- Semantic colors reused decoratively (green headers that aren't about success).
- Dark mode built by inverting the colors, with pure black and pure white and oversaturated accents.
- Hard-coded hex values in components instead of tokens.
