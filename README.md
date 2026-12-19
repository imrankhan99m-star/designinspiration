<div align="center">

<img src="assets/logo.svg" alt="InspireUI" width="360">

### Give your AI coding agent a designer's eye.

An open-source [Agent Skill](https://agentskills.io) that teaches AI coding agents to research, plan, build and review user interfaces the way an experienced product designer does.

[Installation](#installation) · [How it works](#how-it-works) · [Examples](#examples) · [Roadmap](#roadmap) · [Contributing](#contributing)

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![Agent Skills](https://img.shields.io/badge/format-Agent%20Skills-6366f1.svg)

</div>

---

## Why InspireUI?

AI coding agents are excellent at writing code that *works*. Left to their defaults, they tend to produce interfaces that look the same: default blue buttons, a uniform three-card grid, a purple gradient, placeholder copy, and no empty or error states.

If you're an indie hacker, solo founder or vibe coder, you can ship a working product in a weekend. Making it look **professionally designed** is harder:

- You don't know where to find good UI inspiration, or how to turn it into decisions.
- You're not sure which design direction fits your product.
- Your colors, spacing and type drift from screen to screen.
- Your dashboard *works* but doesn't feel premium.
- Your landing page doesn't convert, and you don't know why.

**InspireUI fixes this at the source.** It gives your agent a designer's process and a library of practical design knowledge, so that every interface it builds is intentional, consistent and polished.

## Features

- 🧭 **A 7-step designer workflow:** understand → discover → analyze → define → implement → review → report.
- 🔎 **Inspiration discovery:** picks the right sources for the task (Dribbble, Behance, Mobbin, Awwwards, Godly, Refero, Land-book) and uses only the access your agent actually has.
- 🧪 **Reference analysis:** breaks references into layout, hierarchy, type, color, spacing, grid, components, navigation, interaction and responsiveness, then extracts reusable patterns.
- 🎨 **Design system first:** defines tokens for color, type scale, spacing, radius and shadow *before* writing UI code.
- 🧱 **Stack-aware implementation:** prefers React, Next.js, Tailwind, shadcn/ui and Lucide for new projects, and respects whatever your project already uses.
- ✅ **Visual QA:** renders the UI at desktop and mobile sizes (when browser tools are available) and checks it against a detailed quality checklist.
- 🤝 **Honest by design:** never pretends to have visited a site, never fabricates testimonials or stats, and never claims visual verification it didn't do.
- 📚 **10 practical reference guides** on hierarchy, typography, color, spacing, dashboards, landing pages, mobile, components and QA.

## How it works

InspireUI is a folder of Markdown files. Agents that support the [Agent Skills format](https://agentskills.io) read the short `name` and `description` at startup. They load the full instructions only when a task matches, such as "build a dashboard", "redesign this page" or "make this look better". Reference documents load only when a step needs them, so the skill stays light on context.

```text
┌───────────────┐   ┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│ 1. Understand │ → │ 2. Discover   │ → │ 3. Analyze    │ → │ 4. Define     │
│ product, users│   │ 3–5 relevant  │   │ patterns,     │   │ tokens, type, │
│ stack, system │   │ references    │   │ not pixels    │   │ color, states │
└───────────────┘   └───────────────┘   └───────────────┘   └───────┬───────┘
                                                                    ↓
                    ┌───────────────┐   ┌───────────────┐   ┌───────────────┐
                    │ 7. Report     │ ← │ 6. Review     │ ← │ 5. Implement  │
                    │ decisions,    │   │ screenshots + │   │ in your stack,│
                    │ sources, gaps │   │ QA checklist  │   │ all states    │
                    └───────────────┘   └───────────────┘   └───────────────┘
```

| Step | What the agent does |
|---|---|
| **1. Understand the product** | Reads your code (framework, component library, tokens), then asks at most a few targeted questions about purpose, audience and the main journey. It never silently replaces your design system. |
| **2. Discover inspiration** | Chooses sources by task (landing pages → Awwwards, Godly, Land-book; apps → Mobbin, Dribbble, Behance) and uses your references, its browser or search tools. If it can't browse, it asks you for references or says plainly that none were used. |
| **3. Analyze references** | Extracts layout, hierarchy, typography, color, spacing, grid, components, navigation, interactions and responsive behavior, then synthesizes common patterns, distinctive moves and pitfalls. |
| **4. Define the visual direction** | Writes a one-screen design direction: personality, palette, type scale, spacing, radius, shadows, component and state conventions. |
| **5. Implement** | Builds in your stack, starting with tokens, then the shell, components, realistic content, and loading, empty and error states, responsive behavior and accessibility. |
| **6. Review** | Captures desktop and mobile screenshots when tools allow, runs the [UI quality checklist](references/ui-quality-checklist.md) and fixes issues. |
| **7. Report** | Summarizes the direction, the references actually viewed, the decisions, the files changed, and remaining issues. |

## Installation

InspireUI is plain Markdown with no dependencies. Install it by putting this repository in a folder named `inspireui` inside your agent's skills directory. The folder name must match the skill's `name` field.

### Claude Code

**For one project** (shared with your team through git):

```bash
git clone https://github.com/imrankhan99m-star/designinspiration.git .claude/skills/inspireui
```

**For all your projects** (personal):

```bash
git clone https://github.com/imrankhan99m-star/designinspiration.git ~/.claude/skills/inspireui
```

The result should be `.claude/skills/inspireui/SKILL.md`. Start a new Claude Code session; the skill is discovered automatically. Ask "What skills are available?" to confirm.

### OpenAI Codex

**For one repository:**

```bash
git clone https://github.com/imrankhan99m-star/designinspiration.git .agents/skills/inspireui
```

The result should be `.agents/skills/inspireui/SKILL.md`. Restart Codex so it picks up the new skill. For a user-level install, see the Codex documentation for the skills location your version uses.

### Other compatible agents

Any agent that supports the open [Agent Skills format](https://agentskills.io) can use InspireUI. Installation paths differ between agents. Check your agent's documentation for its skills directory, and place this repository there as a folder named `inspireui`.

### Updating

```bash
cd .claude/skills/inspireui && git pull   # or wherever you installed it
```

> **Tip:** If you're adding the skill to a project that is itself a git repository, you can drop the skill's `.git` folder after cloning (`rm -rf .claude/skills/inspireui/.git`) and commit the files. Or add it as a git submodule.

## Usage

No special commands are needed. Describe what you want, and the agent applies the skill when the task involves UI:

```text
Build a modern project management dashboard.
```

```text
Create a premium landing page for my AI startup.
```

```text
Improve my fintech dashboard UI. It feels cluttered and hard to read.
```

```text
Build a beautiful mobile banking interface in our Expo app.
```

```text
Redesign the settings page using these references: <url1> <url2>
```

To invoke it explicitly in Claude Code, mention it ("Use the inspireui skill to...") or type `/inspireui`.

**For the best results:**
- **Share references** (URLs or screenshots) if you have a look in mind. They always take priority.
- **Give your agent browser or screenshot tools** (for example Playwright or a browser MCP server) so it can research inspiration and visually check its work.
- **Mention your audience and brand** ("for finance teams, should feel trustworthy").

## Examples

Full walkthroughs of the workflow, from research through review:

| Example | Shows |
|---|---|
| [SaaS dashboard](examples/saas-dashboard.md) | Product discovery, KPI-first layout, design tokens, screenshot-driven QA |
| [AI startup landing page](examples/landing-page.md) | Inspiration discovery, conversion-focused structure, honest social proof |
| [Fintech dashboard redesign](examples/fintech-dashboard.md) | Redesign mode, data viz, number formatting, trust and accessibility, working within MUI |
| [Mobile banking app](examples/mobile-app.md) | Mobile-first design, thumb zones, touch targets, React Native and NativeWind |

## What's inside

```text
inspireui/
├── SKILL.md                      # The skill: workflow + ground rules (what the agent reads)
├── references/                   # Loaded on demand by the agent
│   ├── design-principles.md      # Hierarchy, consistency, contrast, affordance, feedback, IA...
│   ├── visual-hierarchy.md       # Actions, headings, grouping, focal points, reading patterns
│   ├── typography-guide.md       # Pairing, scales, weights, line height, SaaS type systems
│   ├── color-systems.md          # Palettes, semantic colors, dark mode, contrast, tokens
│   ├── spacing-layout.md         # Spacing scales, grids, containers, breakpoints, density
│   ├── dashboard-design.md       # Layouts, sidebars, KPIs, tables, charts, filters, states
│   ├── landing-page-design.md    # Hero, CTAs, social proof, features, pricing, FAQ, footer
│   ├── mobile-ui-design.md       # Navigation, touch targets, thumb zones, mobile forms
│   ├── component-patterns.md     # Buttons, cards, inputs, dialogs, tabs, badges, tooltips...
│   └── ui-quality-checklist.md   # The pre-ship review checklist
├── examples/                     # End-to-end walkthroughs
└── assets/logo.svg
```

## Supported agents

| Agent | Status | Install path |
|---|---|---|
| Claude Code | ✅ Supported | `.claude/skills/inspireui/` or `~/.claude/skills/inspireui/` |
| OpenAI Codex | ✅ Supported | `.agents/skills/inspireui/` |
| Other Agent Skills–compatible agents | ✅ Should work | See your agent's docs |

The skill uses only the standard `SKILL.md` format, with no agent-specific configuration. Capabilities like web browsing and screenshots depend on the tools your agent has. The skill adapts to what's available and tells you what it couldn't do.

## Inspiration sources

InspireUI guides agents toward these sources, depending on the task:

| Source | Best for |
|---|---|
| [Dribbble](https://dribbble.com) | Visual direction, dashboard and app concepts |
| [Behance](https://www.behance.net) | In-depth case studies, product design projects |
| [Mobbin](https://mobbin.com) | Real, shipped mobile and web app screens and flows |
| [Awwwards](https://www.awwwards.com) | Award-winning websites, creative landing pages |
| [Godly](https://godly.website) | Curated modern web design, especially SaaS and AI |
| [Refero](https://refero.design) | Searchable real-product UI references |
| [Land-book](https://land-book.com) | Landing page galleries by category |

InspireUI has **no affiliation** with these sites, and **does not include scrapers or API integrations**. Agents use only the access available in their session (your own references, browser or search tools, or APIs you've configured), and they respect logins, terms of service and copyright. References are used for **inspiration and pattern extraction, never copying**.

## Roadmap

These are ideas, not commitments. Feedback decides what gets built.

- [ ] More reference guides: forms and onboarding, data tables in depth, motion and micro-interactions, accessibility deep dive.
- [ ] More examples: settings pages, auth flows, e-commerce, developer documentation sites.
- [ ] Style presets (for example "minimal SaaS", "dark technical", "editorial", "playful") with ready-to-use token sets.
- [ ] Framework notes for Vue, Svelte, SwiftUI and Flutter.
- [ ] An optional helper script for consistent desktop and mobile screenshots.
- [ ] An evaluation suite: before/after tasks to measure the skill's impact.

## Contributing

Contributions are welcome, especially practical design knowledge, new examples and fixes. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. The short version: keep it practical, specific and honest, with no filler, no copyrighted assets, and no fake integrations.

## License

[MIT](LICENSE). Free for personal and commercial use.

---

<div align="center">

**If InspireUI helps you build better interfaces, give the repository a star.** ⭐

It helps other builders find it.

</div>
