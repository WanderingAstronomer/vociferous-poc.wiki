# Design System

This page documents Vociferous's visual design system: CSS custom properties, color tokens, typography, and component styling conventions.

---

## Overview

Vociferous uses a **token-based design system** implemented entirely in CSS custom properties. The frontend is styled with **Tailwind CSS v4** utility classes referencing these tokens. There are no component-scoped `<style>` blocks except for custom animations.

### Design Files

| File | Purpose |
|------|---------|
| `frontend/src/app.css` | Root token definitions (colors, typography, spacing, surfaces) |
| `frontend/tailwind.config.js` | Tailwind v4 configuration |
| Component `.svelte` files | Tailwind utility classes in markup |

---

## Color System

Colors are defined as 10-shade families (0 = lightest, 9 = darkest) plus semantic aliases.

### Gray Scale

| Token | Usage |
|-------|-------|
| `--gray-0` | Pure white |
| `--gray-1` – `--gray-2` | Light text, borders |
| `--gray-3` – `--gray-4` | Secondary/tertiary text |
| `--gray-5` – `--gray-6` | Muted elements |
| `--gray-7` | Panel backgrounds, tertiary surfaces |
| `--gray-8` | Content area backgrounds |
| `--gray-9` | Shell background (title bar, icon rail) |

### Accent Colors

| Family | Purpose |
|--------|---------|
| **Blue** (`--blue-0` to `--blue-9`) | Primary accent, links, focus states, active indicators |
| **Green** (`--green-*`) | Success, recording active |
| **Red** (`--red-*`) | Error, destructive actions, recording pulse |
| **Orange** (`--orange-*`) | Warnings |
| **Purple** (`--purple-*`) | Refinement, AI features |

### Semantic Surface Tokens

| Token | Maps To | Meaning |
|-------|---------|---------|
| `--shell-bg` | Gray-9 | Window frame, title bar, icon rail |
| `--surface-primary` | Gray-9 | Main content background |
| `--surface-secondary` | Gray-8 | Panels, cards |
| `--surface-tertiary` | Gray-7 | Nested containers |
| `--shell-border` | Gray-7 | Structural borders |
| `--content-border` | Blue-4 | Focus / active borders |

### Text Hierarchy

| Token | Maps To | Usage |
|-------|---------|-------|
| `--text-primary` | Gray-2 | Body text |
| `--text-secondary` | Gray-4 | Labels, metadata |
| `--text-tertiary` | Gray-5 | Captions, hints |

### Status Colors

| Token | Usage |
|-------|-------|
| `--accent` | Blue-4 — primary interactive color |
| `--success` | Green — recording active, confirmations |
| `--error` | Red — destructive actions, errors |
| `--warning` | Orange — alerts |
| `--purple` | Purple — refinement/AI indicators |

### Overlay Tokens

| Token | Value | Usage |
|-------|-------|-------|
| `--hover-overlay` | `rgba(255,255,255,0.08)` | Generic hover |
| `--hover-overlay-blue` | `rgba(90,159,212,0.08)` | Blue-tinted hover |
| `--overlay-backdrop` | `rgba(0,0,0,0.5)` | Modal backdrops |

---

## Typography

### Font Stack

- **Body**: Inter (system fallback: sans-serif)
- **Monospace**: JetBrains Mono (system fallback: monospace)

### Font Scale

| Token | Size | Usage |
|-------|------|-------|
| `--font-2xs` | 10px | Micro labels |
| `--font-xs` | 11px | Footnotes |
| `--font-sm` | 12px | Secondary text, metadata |
| `--font-md` | 14px | Body text (default) |
| `--font-lg` | 16px | Subheadings |
| `--font-xl` | 20px | Section headings |
| `--font-2xl` | 28px | Page titles |
| `--font-3xl` | 36px | Display headings |
| `--font-4xl` | 48px | Hero text |

### Font Weights

| Weight | Usage |
|--------|-------|
| 400 (regular) | Body text |
| 600 (semibold) | Headings, emphasis |

---

## Spacing Scale

An 8-step spacing scale used via Tailwind's spacing utilities:

| Token | Value | Usage |
|-------|-------|-------|
| `--space-0` | 4px | Tightest gaps |
| `--space-1` | 8px | Compact spacing |
| `--space-2` | 12px | Default gaps |
| `--space-3` | 16px | Standard padding |
| `--space-4` | 24px | Section spacing |
| `--space-5` | 32px | Generous padding |
| `--space-6` | 48px | Large separators |
| `--space-7` | 64px | Maximum spacing |

### Border Radius

| Token | Value |
|-------|-------|
| `--radius-sm` | 4px |
| `--radius-md` | 8px |
| `--radius-lg` | 12px |
| `--radius-xl` | 16px |
| `--radius-full` | 9999px |

---

## UI Scaling

The application supports zoom levels from 100% to 200%, controlled in Settings → Appearance. Scaling is applied via `document.documentElement.style.zoom` in JavaScript — no CSS media queries needed.

---

## Styling Conventions

### Rules

1. **Use Tailwind utility classes** for all layout, spacing, color, and typography
2. **Reference CSS custom properties** via `var(--token-name)` in Tailwind arbitrary values: `bg-[var(--surface-primary)]`
3. **No `<style>` blocks** unless creating custom animations or keyframes
4. **No inline styles** except for dynamic values (e.g., calculated positions, zoom)
5. **Dark theme only** — no light mode. All tokens are calibrated for dark backgrounds

### Component Pattern

```svelte
<div class="flex flex-col gap-[var(--space-2)] p-[var(--space-3)] rounded-[var(--radius-md)] bg-[var(--surface-secondary)] border border-[var(--shell-border)]">
  <h2 class="text-[var(--font-lg)] font-semibold text-[var(--text-primary)]">Title</h2>
  <p class="text-[var(--font-sm)] text-[var(--text-secondary)]">Description</p>
</div>
```

---

## See Also

- [UI Views Overview](UI-Views-Overview) — Shared components and stores
- [Architecture](Architecture) — Frontend/backend boundary
