# cursor-design-rules

**3 free design rules that stop your AI from shipping amateur UI.**

Load them into Cursor, Claude Code, Lovable, or Codex — and watch the difference in your next prompt.

---

## The Problem

AI coding tools generate functional code. But the UI looks like this:

```
padding: 13px          <- not on the 8px grid
font-size: 12px        <- below minimum body text
3 blue buttons         <- competing CTAs, no hierarchy
contrast: 2.1:1        <- fails WCAG accessibility
```

Nobody told your AI the rules. So it guesses. And it guesses wrong.

## The Fix

Load design rules as context. Your AI reads them before generating UI.

```
padding: 16px          <- 8px grid compliant
font-size: 16px        <- meets minimum body text
1 primary CTA          <- clear visual hierarchy
contrast: 5.74:1       <- passes WCAG AA
```

Same prompt. Same AI. Different output — because now it knows the rules.

---

## What's Included (Free)

This repo contains **3 of 36 rules** from [Design Foundation](https://foundation.alexwolf.studio):

| Rule | What it covers |
|------|---------------|
| **Core Principles** | 7 pillars of visual design, 8px grid, touch targets, hierarchy, trade-off chain |
| **Anti-Patterns** | 27 things your AI will never do again (oval buttons, color soup, illegible text, dark patterns) |
| **Design Judgment** | When to follow rules vs. when to break them. The most important rule in the system. |

These 3 rules eliminate the worst mistakes. They're the 20% that fix 80% of the problems.

---

## Quick Start

### Cursor

Copy `.cursorrules` to your project root:

```bash
cp .cursorrules /path/to/your/project/.cursorrules
```

Cursor reads it automatically on every prompt.

### Claude Code

Copy to `.claude/rules/`:

```bash
mkdir -p /path/to/your/project/.claude/rules
cp .cursorrules /path/to/your/project/.claude/rules/design-foundation.md
```

### Lovable

Paste the contents into your project's Knowledge file.

### Codex

Append to your `AGENTS.md`:

```bash
cat .cursorrules >> /path/to/your/project/AGENTS.md
```

### Any other AI tool

The rules are plain Markdown. Paste them into any system prompt, context file, or instruction set.

---

## Want All 36 Rules?

The free version stops the worst mistakes. The **Pro version** includes the complete system:

- Typography (sizes, weights, line-height, font pairing)
- Colors (palettes, semantic tokens, dark mode, contrast)
- Layout & spacing (8px grid, margins, breakpoints, density)
- Buttons, forms, navigation, cards, modals
- Motion & animation (easing curves, durations, micro-interactions)
- Accessibility (WCAG 2.2 complete)
- 9 world-class app analyses (Airbnb, Spotify, Linear, Nubank, Uber)
- 100+ psychology principles
- And more...

**36 rules. 79,444 words. One-time purchase.**

[**Get Design Foundation Pro — €25**](https://foundation.alexwolf.studio/#pricing)

---

## Based On

- Don Norman — *The Design of Everyday Things*
- Jakob Nielsen — 10 Usability Heuristics
- Jon Yablonski — Laws of UX
- Susan Weinschenk — 100 Things Every Designer Needs to Know About People
- Material Design 3
- Apple Human Interface Guidelines
- WCAG 2.2

---

## License

The `.cursorrules` file in this repo is free to use in any project — personal, client, or commercial. No attribution required.

The full 36-rule Pro version is available at [foundation.alexwolf.studio](https://foundation.alexwolf.studio).

---

Made by [Studio Alex Wolf](https://alexwolf.studio)
