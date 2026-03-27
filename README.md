# react-ui-architect

A comprehensive Claude Code skill for building production-grade React interfaces — combining aesthetic design thinking, 99+ UX rules, React performance patterns, and WCAG accessibility into a single actionable guide.

## What It Does

When you build React UI with this skill active, Claude follows a structured 7-phase process:

1. **Design Thinking** — commits to a bold, intentional aesthetic direction before writing a single line
2. **Visual Design System** — typography (scale, pairing, fluid sizing), color tokens (CSS variables), spacing, animation timing
3. **UX Rules** — priority-ordered checklist: accessibility → touch → performance → forms → navigation
4. **React Patterns** — waterfall prevention, bundle optimization, composition, hydration safety, i18n
5. **Visual Depth** — gradient meshes, grain overlays, layered transparencies instead of flat solid colors
6. **Dark Mode** — proper implementation (tonal variants, `color-scheme`, `theme-color`)
7. **Code Quality Checklist** — anti-pattern detection before every ship

## Sources

This skill distills the best from 6 public resources:

| Source | What was taken |
|--------|---------------|
| [Anthropic Frontend Design](https://claude.com/plugins/frontend-design) | Bold aesthetics, anti-"AI slop" rules, visual depth techniques |
| [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 99 UX rules from Apple HIG / Material Design / WCAG, 10 priority categories |
| [Vercel Web Design Guidelines](https://github.com/vercel-labs/agent-skills) | 100+ specific rules: accessibility, forms, animation, typography, anti-patterns |
| [Vercel React Best Practices](https://github.com/vercel-labs/agent-skills) | 65 rules: waterfall elimination, bundle size, re-render optimization |
| [Vercel Composition Patterns](https://github.com/vercel-labs/agent-skills) | Component architecture: compound components, composition over boolean props |
| [Bencium UX Designer](https://github.com/bencium/bencium-claude-code-design-skill) | Color system architecture, typography philosophy, WCAG accessibility spec, motion spec |
| [AccessLint](https://github.com/accesslint/claude-marketplace) | WCAG 1.4.1 (color-only), 1.4.3 (contrast), 2.4.4 (link purpose) violation patterns |

## Installation

### Option A — Copy to global skills (works everywhere)

```bash
mkdir -p ~/.claude/skills/react-ui-architect
cp .claude/skills/react-ui-architect/SKILL.md ~/.claude/skills/react-ui-architect/SKILL.md
```

### Option B — Copy to project skills (works only in this project)

```bash
mkdir -p .claude/skills/react-ui-architect
cp .claude/skills/react-ui-architect/SKILL.md .claude/skills/react-ui-architect/SKILL.md
```

Claude Code automatically discovers skills in both `~/.claude/skills/` and `.claude/skills/` within your project.

## Usage

Once installed, Claude Code will automatically invoke this skill when you ask to:

- Build a new page, component, or layout
- Design or redesign UI
- Review existing UI for quality/accessibility/performance
- Add dark mode, animations, or responsive behavior
- Create a dashboard, landing page, form, modal, chart, etc.

You can also invoke it directly:

```
/react-ui-architect build a pricing page for a SaaS product
```

## Skill Structure

```
.claude/skills/react-ui-architect/
└── SKILL.md          ← The skill definition (all phases + rules)
```

### SKILL.md phases

```
Phase 1: Design Thinking        → aesthetic direction, anti-patterns to avoid
Phase 2: Visual Design System   → typography scale, color system, layout, animation, SVG
Phase 3: UX Rules (priority)    → accessibility, touch, performance, forms, navigation
Phase 4: React Patterns         → waterfalls, bundle, composition, rendering, hydration, i18n
Phase 5: Backgrounds & Depth    → gradient meshes, real grain SVG, textures, depth
Phase 6: Dark Mode              → full CSS variable set (light + dark), tonal variants
Phase 7: Code Quality           → pre-ship checklist + anti-pattern detection (WCAG-specific)
```

## Key Rules Highlights

### Design
- Pick a **bold aesthetic direction** — never a timid middle ground
- Never use Inter, Roboto, Arial as headline fonts
- Never use purple gradients on white (the "AI slop" look)
- Use SVG icons (Lucide, Heroicons) — never emoji

### Accessibility (CRITICAL)
- `4.5:1` contrast for normal text, `3:1` for large text and UI components
- Visible `:focus-visible` rings — never `outline: none` without replacement
- `aria-label` on all icon-only buttons
- `aria-live="polite"` for async updates (toasts, validation)
- Never `<div onClick>` — use `<button>` for actions, `<a>` for links

### Performance (CRITICAL)
- Parallelize independent data fetches with `Promise.all()`
- Strategic `<Suspense>` boundaries — fast data appears first
- Avoid barrel imports — use direct imports
- Virtualize lists with 50+ items
- Animate only `transform` / `opacity` — never `width/height/top/left`

### React
- Use `.toSorted()` not `.sort()` on state/props
- `useEffectEvent` for stable callbacks in effects
- `dynamic(() => import(...))` for heavy non-critical components
- Compound components over boolean prop proliferation

### Hydration & i18n
- Guard date/time rendering against server vs client mismatch
- Use `Intl.DateTimeFormat` / `Intl.NumberFormat` — never hardcoded formats
- `suppressHydrationWarning` only where truly needed

### Anti-patterns (flag immediately)
```
transition: all                     → list properties explicitly
outline: none without focus-visible → breaks accessibility
<div onClick>                       → use <button> or <a>
.sort() on state                    → use .toSorted()
barrel imports from large libs      → use direct imports
"..." instead of "…"                → use proper ellipsis
autoFocus on mobile                 → avoid (disrupts UX)
```

## Contributing

PRs welcome — especially for:
- New aesthetic direction examples with code
- Additional UX rules with real-world sources
- Framework-specific sections (Next.js App Router, Remix, etc.)

## License

MIT
