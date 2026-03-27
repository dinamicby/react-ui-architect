---
name: react-ui-architect
description: "Comprehensive React UI/UX design system for building production-grade interfaces. Use when building, designing, reviewing, or improving any React web component, page, or application. Covers: visual design (typography, color, layout, animation), UX patterns (accessibility, forms, navigation, touch), React performance (rendering, state, composition), and code quality. Triggers on: build UI, create component, design page, review UX, check accessibility, improve interface, add dark mode, responsive design, animation, dashboard, landing page, form, modal, sidebar, navbar, card, table, chart."
---

# React UI Architect — Design Intelligence & Implementation Guide

Comprehensive skill for building distinctive, accessible, production-grade React interfaces. Combines aesthetic design thinking, UX best practices (99+ rules from Apple HIG, Material Design, WCAG), React performance patterns, and component architecture.

## When to Apply

**Must use** when the task involves:
- Building new pages, layouts, or components
- Choosing colors, fonts, spacing, or styles
- Reviewing UI for UX, accessibility, or visual quality
- Implementing animations, responsive behavior, or dark mode
- Creating dashboards, landing pages, forms, modals, charts
- Refactoring component architecture or improving perceived quality

**Skip** when: pure backend logic, API/database design, DevOps, non-visual scripts.

---

## Phase 1: Design Thinking

Before writing code, commit to a clear aesthetic direction.

### 1.1 Understand Context

- **Purpose**: What problem does this interface solve? Who uses it?
- **Audience**: Developer tool, consumer app, enterprise SaaS, creative portfolio?
- **Constraints**: Framework, performance budget, accessibility requirements

### 1.2 Choose Aesthetic Direction

Pick a **bold, intentional** direction — not a timid middle ground:

| Direction | Character | When to Use |
|-----------|-----------|-------------|
| Brutally minimal | Stark, functional, lots of white space | Developer tools, productivity |
| Luxury/refined | Elegant, serif fonts, gold/deep tones | Premium products, fashion |
| Retro-futuristic | Neon, monospace, grid-heavy, dark | Tech/cyber products |
| Organic/natural | Rounded, warm, earthy tones, textures | Wellness, sustainability |
| Editorial/magazine | Large type, grid-breaking, dramatic | Content platforms, portfolios |
| Playful/toy-like | Bright colors, rounded, bouncy motion | Consumer apps, kids |
| Industrial/utilitarian | Dense info, mono fonts, muted palette | Data tools, admin panels |
| Art deco/geometric | Sharp angles, gold accents, symmetry | Luxury, finance |
| Glassmorphism | Frosted glass, blur, transparency | Modern SaaS, dashboards |
| Bento grid | Card-based asymmetric grid layouts | Feature showcases, portfolios |

**CRITICAL**: Execute the chosen direction with precision. Bold maximalism and refined minimalism both work — the key is intentionality, not intensity.

### 1.3 Anti-Patterns — NEVER Do

- Default to Inter, Roboto, Arial, or system fonts
- Use purple gradients on white backgrounds (the "AI slop" look)
- Use emoji as icons (always use SVG: Lucide, Heroicons, Phosphor)
- Mix flat and skeuomorphic styles randomly
- Create cookie-cutter designs without context-specific character
- Converge on the same fonts across different projects (e.g., Space Grotesk everywhere)

---

## Phase 2: Visual Design System

### 2.1 Typography

**Philosophy**: Typography is the primary design element — it conveys personality and hierarchy.

**Font Selection Rules**:
- Use 2-3 typefaces maximum
- Pair a **distinctive display font** with a **refined body font**
- Limit to 3 weights per typeface (Regular 400, Medium 500, Bold 700)
- Prefer variable fonts for performance and fine control
- Headlines: prioritize emotion and personality
- Body: prioritize legibility and reading comfort
- UI labels: prioritize clarity and scannability

**Typographic Scale** (1.25x ratio, base 16px):
```
xs:   10px  (0.625rem)
sm:   13px  (0.8rem)
base: 16px  (1rem)
lg:   20px  (1.25rem)
xl:   25px  (1.563rem)
2xl:  31px  (1.953rem)
3xl:  39px  (2.441rem)
4xl:  49px  (3.052rem)
5xl:  61px  (3.815rem)
```

**Spacing & Readability**:
- Line height: 1.5-1.75 for body text
- Line length: 45-75 characters (60-70 ideal)
- Letter spacing: tighter for headlines (-0.02em), looser for small text (+0.01em)
- `font-variant-numeric: tabular-nums` for number columns
- `text-wrap: balance` or `text-pretty` on headings
- Responsive: `clamp(2rem, 5vw, 4rem)` for fluid sizing

**Font Pairing Strategies**:
- Serif headline + Sans body = editorial, trustworthy
- Geometric headline + Humanist body = modern, warm
- Bold sans headline + Light sans body = clean, contemporary
- Display headline + System body = distinctive yet performant

### 2.2 Color System

**Architecture** — two roles:

1. **Base/Neutral Palette (4-5 colors)**:
   - Backgrounds (lightest)
   - Surface colors (cards, inputs)
   - Borders and dividers
   - Secondary text
   - Primary text (darkest)

2. **Accent Palette (1-3 colors)**:
   - Primary action (CTA buttons)
   - Status (success green, error red, warning amber, info blue)
   - Focus/hover states

**Implementation**:
```css
:root {
  /* Neutrals */
  --bg-primary: #fafaf9;
  --bg-surface: #ffffff;
  --border: #e7e5e4;
  --text-secondary: #78716c;
  --text-primary: #1c1917;

  /* Accents */
  --accent-primary: #0d9488;
  --accent-hover: #0f766e;
  --status-error: #dc2626;
  --status-success: #16a34a;
  --status-warning: #d97706;
  --status-info: #2563eb;
}
```

**Rules**:
- Use CSS variables for all colors — never raw hex in components
- Dominant color + sharp accent > timid evenly-distributed palette
- Warm greys (beige undertones) = approachable, organic
- Cool greys (blue undertones) = modern, professional
- Dark mode: use desaturated/lighter tonal variants, not inverted colors
- Avoid default SaaS blue (#3B82F6) unless it truly fits the brand
- Test: "Does this look AI-generated?" If yes, change it

**Accessibility**:
- Normal text contrast: 4.5:1 minimum (WCAG AA)
- Large text contrast: 3:1 minimum
- Never convey information by color alone — add icon or text

### 2.3 Spatial Composition & Layout

**Spacing System** — 4px base, 8dp increments:
```
4px / 8px / 12px / 16px / 24px / 32px / 48px / 64px / 96px
```

**Layout Principles**:
- Mobile-first, scale up to tablet/desktop
- Breakpoints: 375 / 768 / 1024 / 1440
- Max content width: max-w-6xl or max-w-7xl
- Use `min-h-dvh` over `100vh` on mobile
- Grid/flex with `gap` for spacing (not margins on children)
- `env(safe-area-inset-*)` for notch/edge devices

**Creating Visual Interest**:
- Unexpected layouts, asymmetry, overlap, diagonal flow
- Grid-breaking elements for emphasis
- Generous negative space OR controlled density (pick one)
- Visual hierarchy via size, spacing, contrast — not color alone

**Z-index Scale**:
```
0 / 10 / 20 / 40 / 100 / 1000
```

### 2.4 Animation & Motion

**Duration & Timing**:
- Micro-interactions: 150-300ms
- Complex transitions: up to 400ms
- Never exceed 500ms for UI animations
- Exit animations: 60-70% of enter duration

**Easing**:
- Enter: ease-out
- Exit: ease-in
- Interactive: spring/physics-based for natural feel
- Never use linear for UI transitions

**Performance Rules**:
- Animate ONLY `transform` and `opacity` (compositor-friendly)
- Never animate width/height/top/left
- Never `transition: all` — list properties explicitly
- Honor `prefers-reduced-motion` always
- Animations must be interruptible by user input

**High-Impact Patterns**:
- Staggered page load reveals (`animation-delay` 30-50ms per item)
- Shared element transitions between screens
- Subtle scale (0.95-1.05) on press for tappable elements
- Crossfade for content replacement within same container
- Scroll-triggered reveals using IntersectionObserver

**SVG Animations**:
- Apply transforms to a `<g>` wrapper, not directly on SVG elements
- Set `transform-box: fill-box; transform-origin: center` on the wrapper
- Set correct `transform-origin` before animating rotation/scale

**React Implementation**:
- Use Motion library (framer-motion) when available
- CSS-only for simple transitions
- `useEffectEvent` for stable animation callbacks

---

## Phase 3: UX Rules (Priority Order)

### 3.1 Accessibility (CRITICAL)

| Rule | Requirement |
|------|-------------|
| `color-contrast` | 4.5:1 for normal text, 3:1 for large text |
| `focus-states` | Visible focus rings on all interactive elements. Use `:focus-visible`, never `outline: none` without replacement |
| `alt-text` | Descriptive alt for meaningful images, `alt=""` for decorative |
| `aria-labels` | `aria-label` for icon-only buttons |
| `keyboard-nav` | Tab order matches visual order, full keyboard support |
| `form-labels` | `<label>` with `htmlFor` or wrapping control |
| `semantic-html` | `<button>` for actions, `<a>` for navigation, never `<div onClick>` |
| `heading-hierarchy` | Sequential h1-h6, no level skip |
| `skip-links` | Skip to main content for keyboard users |
| `reduced-motion` | Respect `prefers-reduced-motion` |
| `aria-live` | `aria-live="polite"` for async updates (toasts, validation) |
| `color-not-only` | Don't convey info by color alone |

### 3.2 Touch & Interaction (CRITICAL)

| Rule | Requirement |
|------|-------------|
| `touch-target` | Min 44x44px (Apple) / 48x48dp (Material) |
| `touch-spacing` | Min 8px gap between touch targets |
| `hover-not-required` | Use click/tap for primary interactions |
| `loading-feedback` | Disable button + show spinner during async |
| `cursor-pointer` | On all clickable elements |
| `tap-delay` | `touch-action: manipulation` to remove 300ms delay |
| `tap-feedback` | Visual feedback within 100ms of tap |
| `safe-area` | Keep targets away from notch/Dynamic Island/gesture bar |

### 3.3 Performance (HIGH)

| Rule | Requirement |
|------|-------------|
| `image-optimization` | WebP/AVIF, srcset/sizes, lazy load below fold |
| `image-dimensions` | Always declare width/height (prevent CLS) |
| `font-loading` | `font-display: swap`, preload critical fonts |
| `lazy-components` | Dynamic import / route-level splitting |
| `virtualize-lists` | Lists >50 items must be virtualized |
| `no-layout-reads` | No `getBoundingClientRect` in render |
| `debounce-throttle` | High-frequency events: scroll, resize, input |
| `skeleton-loading` | Skeleton screens for >300ms loads |
| `content-jumping` | Reserve space for async content (CLS < 0.1) |
| `content-visibility` | Use `content-visibility: auto` on off-screen sections for rendering perf |
| `scroll-margin-top` | Add `scroll-margin-top` on anchor targets to offset fixed headers |

### 3.4 Forms & Feedback (MEDIUM)

| Rule | Requirement |
|------|-------------|
| `input-labels` | Visible label per input (not placeholder-only) |
| `input-types` | Semantic types (`email`, `tel`, `number`) for correct keyboard |
| `autocomplete` | `autocomplete` attribute on relevant fields |
| `error-placement` | Error below related field, focus first error |
| `inline-validation` | Validate on blur, not per keystroke |
| `required-indicators` | Mark required fields (asterisk) |
| `submit-feedback` | Loading -> success/error state |
| `confirmation` | Confirm before destructive actions |
| `empty-states` | Helpful message + action when no content |
| `toast-auto-dismiss` | Auto-dismiss toasts in 3-5s |
| `progressive-disclosure` | Reveal complex options progressively |
| `min-input-height` | Mobile input height >= 44px |
| `no-paste-block` | Never `onPaste` + `preventDefault` |
| `form-autosave` | Long forms auto-save drafts |
| `disabled-states` | Reduced opacity (0.4-0.5) + `cursor: not-allowed` + `aria-disabled` |
| `error-recovery` | Error messages must state cause + how to fix (not just "Invalid input") |
| `unsaved-warning` | Warn before navigation with unsaved changes (`beforeunload` or router guard) |

### 3.5 Navigation (HIGH)

| Rule | Requirement |
|------|-------------|
| `url-reflects-state` | Filters, tabs, pagination in query params |
| `links-are-links` | `<a>`/`<Link>` for navigation (Cmd+click support) |
| `back-behavior` | Predictable back navigation, preserve scroll/state |
| `deep-linking` | All key screens reachable via URL |
| `bottom-nav-limit` | Max 5 items with labels + icons |
| `nav-active-state` | Current location visually highlighted |
| `modal-escape` | Clear close affordance on modals/sheets |
| `modal-scroll-lock` | `overscroll-behavior: contain` on modals/drawers/sheets |
| `adaptive-nav` | Large screens: sidebar; small: bottom/top nav |
| `state-preservation` | Back navigation restores scroll, filters, input |

---

## Phase 4: React Implementation Patterns

### 4.1 Component Architecture

**Composition Over Boolean Props**:
```tsx
// BAD: boolean prop proliferation
<Button primary large rounded disabled loading />

// GOOD: explicit variants + composition
<Button variant="primary" size="lg">
  {isLoading ? <Spinner /> : 'Submit'}
</Button>
```

**Compound Components for Complex UI**:
```tsx
<Select>
  <Select.Trigger />
  <Select.Content>
    <Select.Item value="a">Option A</Select.Item>
  </Select.Content>
</Select>
```

**Key Rules**:
- Create explicit variant components instead of boolean modes
- Use `children` for composition, not `renderX` props
- Provider is the only place that knows how state is managed
- React 19+: no `forwardRef`, use `use()` instead of `useContext()`

### 4.2 Rendering Performance

**State Management**:
- Lift state to smallest necessary scope
- Split contexts: separate frequently-changing state from stable state
- Use `useSyncExternalStore` for external state
- Minimize state subscriptions

**Memoization** (use only when measured):
```tsx
// Memoize expensive derived data
const sorted = useMemo(
  () => items.toSorted((a, b) => a.name.localeCompare(b.name)),
  [items]
)

// Stable callbacks for child components
const handleClick = useCallback((id: string) => {
  setSelected(id)
}, [])
```

**Key Rules**:
- Never use `.sort()` — use `.toSorted()` (immutable)
- Hoist constants outside components
- Hoist RegExp creation to module scope or `useMemo`
- Use `Set`/`Map` for O(1) lookups instead of `.includes()`
- Use `flatMap` instead of `.map().filter(Boolean)`
- Cache `localStorage`/`sessionStorage` reads in memory
- Use `requestIdleCallback` for non-critical work (analytics, prefetch)

### 4.3 Effects & Subscriptions

```tsx
// Module-level init guard (not in useEffect)
let didInit = false
function App() {
  useEffect(() => {
    if (didInit) return
    didInit = true
    initializeApp()
  }, [])
}

// Stable event handlers with useEffectEvent
const onSearch = useEffectEvent(callback)
useEffect(() => {
  const timeout = setTimeout(() => onSearch(query), 300)
  return () => clearTimeout(timeout)
}, [query])
```

### 4.4 Data Loading & Waterfalls (CRITICAL)

**Never chain sequential fetches — parallelize**:
```tsx
// BAD: waterfall (3 sequential round trips)
const user = await getUser(id)
const posts = await getPosts(user.id)
const comments = await getComments(posts[0].id)

// GOOD: parallel where possible
const [user, settings] = await Promise.all([getUser(id), getSettings(id)])
const posts = await getPosts(user.id)
```

**Strategic Suspense boundaries** — place at data boundaries, not component boundaries:
```tsx
// Avoid: one giant Suspense wrapping everything
// Prefer: granular boundaries so fast data appears first
<Suspense fallback={<UserSkeleton />}>
  <UserHeader />
</Suspense>
<Suspense fallback={<PostsSkeleton />}>
  <PostsList />
</Suspense>
```

**Other rules**:
- Fetch in Server Components or route loaders, not `useEffect`
- Use SWR/React Query for client-side data (deduplication built-in)
- Use `React.cache()` for server-side deduplication across components
- `<Suspense>` + `React.lazy` for code splitting
- Preconnect to CDN/API domains: `<link rel="preconnect">`

### 4.5 Bundle Optimization (CRITICAL)

```tsx
// BAD: barrel imports pull entire library into bundle
import { Button, Input, Modal } from '@/components'

// GOOD: direct imports
import { Button } from '@/components/Button'

// GOOD: conditional/deferred heavy libraries
const Chart = dynamic(() => import('recharts'), { ssr: false })

// GOOD: preload on user intent (hover = likely click)
const onHover = () => import('./HeavyModal')
```

**Rules**:
- Avoid barrel (`index.ts`) re-exports for large component libraries
- Use `dynamic(() => import(...))` for heavy non-critical components
- Preload modules on hover/focus before user actually clicks
- Split code by route — don't load page B's dependencies on page A

### 4.6 Hydration Safety

- Inputs with `value` must have `onChange` (or use `defaultValue` for uncontrolled)
- Date/time rendering: guard against server vs client mismatch
- `suppressHydrationWarning` only on elements that truly differ (timestamps, random IDs)
- Prefer uncontrolled inputs when possible; controlled inputs must be cheap per keystroke

### 4.7 Internationalization

- Dates/times: `Intl.DateTimeFormat` — never hardcoded formats like `MM/DD/YYYY`
- Numbers/currency: `Intl.NumberFormat` — never manual formatting
- Language detection: `Accept-Language` header or `navigator.languages`, not IP geolocation
- Text containers must handle variable-length translations (avoid fixed widths for labels)

---

## Phase 5: Backgrounds & Visual Depth

Create atmosphere instead of flat solid colors:

**Techniques**:
- Gradient meshes with CSS `radial-gradient` / `conic-gradient`
- Noise/grain overlays via SVG filters
- Geometric patterns with CSS `repeating-linear-gradient`
- Layered transparencies for depth
- Dramatic shadows on key elements
- Custom cursors for interactive areas
- Subtle animated backgrounds (CSS/SVG, slow, looping)

**Implementation**:
```css
/* Grain overlay — real noise SVG filter */
.grain::before {
  content: '';
  position: fixed;
  inset: 0;
  opacity: 0.04;
  pointer-events: none;
  z-index: 9999;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E");
}

/* Gradient mesh */
.mesh-bg {
  background:
    radial-gradient(at 20% 80%, var(--accent-primary) 0%, transparent 50%),
    radial-gradient(at 80% 20%, var(--accent-secondary) 0%, transparent 50%),
    var(--bg-primary);
}
```

---

## Phase 6: Dark Mode

**Rules**:
- Design light/dark variants together
- Dark mode uses desaturated/lighter tonal variants, not simple inversion
- Set `color-scheme: dark` on `<html>`
- Set `<meta name="theme-color">` to match page background
- Test contrast separately for dark mode
- Native `<select>`: explicit `background-color` and `color` for Windows

**Implementation**:
```css
:root {
  color-scheme: light dark;
  --bg-primary: #fafaf9;
  --bg-surface: #ffffff;
  --border: #e7e5e4;
  --text-secondary: #78716c;
  --text-primary: #1c1917;
  --accent-primary: #0d9488;
  --accent-hover: #0f766e;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg-primary: #0c0a09;
    --bg-surface: #1c1917;
    --border: #292524;
    --text-secondary: #a8a29e;
    --text-primary: #fafaf9;
    --accent-primary: #2dd4bf;  /* lighter/desaturated for dark bg */
    --accent-hover: #5eead4;
  }
}
```

---

## Phase 7: Code Quality Checklist

### Before Shipping — Verify:

**Visual**:
- [ ] Bold, intentional aesthetic — not generic
- [ ] Consistent color tokens via CSS variables
- [ ] Typography hierarchy clear and distinctive
- [ ] Responsive across mobile/tablet/desktop
- [ ] Dark mode tested and polished
- [ ] Animations respect `prefers-reduced-motion`

**UX**:
- [ ] All interactive elements keyboard-accessible
- [ ] Focus states visible (`focus-visible`)
- [ ] Touch targets >= 44px
- [ ] Forms have visible labels + inline validation
- [ ] Empty states handled gracefully
- [ ] Destructive actions have confirmation
- [ ] URL reflects UI state

**Performance**:
- [ ] Images optimized (WebP/AVIF, dimensions, lazy loading)
- [ ] Fonts preloaded with `font-display: swap`
- [ ] Large lists virtualized
- [ ] Code-split by route
- [ ] No layout thrashing in render

**Accessibility**:
- [ ] WCAG AA contrast (4.5:1 text, 3:1 large)
- [ ] Semantic HTML (`button`, `a`, `label`, `table`)
- [ ] `aria-label` on icon-only buttons
- [ ] `aria-live` for async updates
- [ ] No `outline: none` without replacement
- [ ] Skip link present

**React**:
- [ ] Immutable state updates (toSorted, toSpliced)
- [ ] No unnecessary re-renders
- [ ] Effects cleaned up properly
- [ ] Stable callback references for subscriptions
- [ ] Server Components for data fetching where possible

---

## Anti-Pattern Detection

Flag these immediately in any code review:

```
user-scalable=no or maximum-scale=1    → disabling zoom
onPaste + preventDefault               → blocking paste
transition: all                        → list properties explicitly
outline: none without focus-visible    → broken accessibility
<div onClick> for navigation           → use <a>/<Link>
<div>/<span> with click handlers       → use <button>
Images without dimensions              → causes CLS
Large arrays .map() without virtual    → virtualize 50+ items
Form inputs without labels             → accessibility violation
Icon buttons without aria-label        → screen reader invisible
Hardcoded date/number formats          → use Intl.*
.sort() on state/props                 → use .toSorted()
useEffect for data fetching            → use loader/server component
barrel imports from large libs         → use direct file imports
"..." instead of "…"                   → use proper ellipsis character
straight quotes " instead of " "       → use curly quotes
autoFocus on mobile                    → avoid (disrupts mobile UX)
```

### Accessibility-Specific Anti-Patterns (WCAG 2.1)

**Color contrast violations** (WCAG 1.4.3 / 1.4.11):
- Text < 4.5:1 contrast ratio
- Large text (18pt+ or 14pt+ bold) < 3:1
- UI component borders/states < 3:1 against adjacent background
- Text inside UI components: must meet 4.5:1, not the relaxed 3:1 UI threshold

**Color as only indicator** (WCAG 1.4.1):
- Links distinguished from text only by color (no underline/icon)
- Form validation shown only via red border (no error message text)
- Required fields marked only by color (missing text/asterisk label)
- Success/error states shown only through color (no icon/text)
- Data charts differentiated only by color (no patterns/labels/direct labels)

**Link purpose violations** (WCAG 2.4.4):
- Generic link text: "click here", "read more", "learn more"
- Duplicate links pointing to different destinations
- Image-only links without alt text
- URL-only links as visible text
- Download links missing file type/size info

---

## Quick Decision Matrix

| Need | Action |
|------|--------|
| New page/component | Phase 1 (design thinking) -> Phase 2 (design system) -> Phase 4 (React patterns) |
| Review existing UI | Phase 3 (UX rules) -> Phase 7 (checklist) -> Anti-pattern detection |
| Fix visual issue | Phase 2 (relevant subsection) |
| Improve performance | Phase 3.3 + Phase 4.2 + Phase 4.5 (bundle) |
| Add dark mode | Phase 6 |
| Add animation | Phase 2.4 |
| Component refactor | Phase 4.1 (architecture) |
| Accessibility audit | Phase 3.1 + Phase 7 checklist + Anti-pattern WCAG section |
| Data fetching issues | Phase 4.4 (waterfalls) |
| Internationalization | Phase 4.7 |
| SSR/hydration bugs | Phase 4.6 |
