# Components

> Core UI component specifications. All Figma components and Stitch-generated screens must conform to these specs.

---

## Buttons

### Primary
```
background: --color-primary (#00F0FF)
color: --color-text-inverse (#0A0A0F)
font: Inter, 600, --text-base (16px)
padding: 10px 24px
border-radius: 6px
border: none
height: 44px (minimum)
```
- Hover: `--color-primary-hover`, scale 1.02
- Active: scale 0.98
- Disabled: 40% opacity, no hover effects
- Focus: 2px `--color-primary` ring, 2px offset

### Secondary
```
background: transparent
color: --color-text-primary
font: Inter, 500, --text-base
padding: 10px 24px
border-radius: 6px
border: 1px solid --color-border
height: 44px (minimum)
```
- Hover: `--color-bg-tertiary` background, `--color-border-hover` border
- Focus: same as primary

### Ghost
```
background: transparent
color: --color-text-secondary
padding: 8px 16px
border-radius: 6px
border: none
```
- Hover: `--color-bg-tertiary`, `--color-text-primary`

### Danger
```
background: --color-error (#FF4444)
color: white
```
Same sizing as primary. Only for destructive actions.

### Icon Button
```
width: 36px
height: 36px
border-radius: 6px
display: flex; align-items: center; justify-content: center;
```
Same states as ghost button.

---

## Cards

```
background: --color-bg-secondary (#12121A)
border: 1px solid --color-border (#2A2A3A)
border-radius: 8px
padding: 20px
```

### Card Variants
- **Interactive card:** Hover → `--color-bg-tertiary`, border → `--color-border-hover`, cursor pointer
- **Agent card:** Header with status dot + agent name, body with last action, footer with department badge
- **Stat card:** Large number (Inter 700, `--text-3xl`), label below (`--text-sm`, `--color-text-secondary`)

---

## Inputs

```
background: --color-bg-input (#0D0D14)
color: --color-text-primary
border: 1px solid --color-border
border-radius: 4px
padding: 10px 14px
font: Inter, 400, --text-base
height: 44px
```
- Placeholder: `--color-text-tertiary`
- Focus: border → `--color-border-active`, ring: 2px `--color-primary` with 40% opacity
- Error: border → `--color-error`
- Disabled: 40% opacity

### Textarea
Same as input but `min-height: 100px`, `resize: vertical`.

### Select
Same as input with custom dropdown arrow (chevron, `--color-text-secondary`).

---

## Badges

```
font: Inter, 500, --text-xs (12px)
padding: 2px 8px
border-radius: 100px (pill)
text-transform: uppercase
letter-spacing: 0.05em
```

### Badge Variants
| Type | Background | Color |
|------|-----------|-------|
| Department | `--color-primary-muted` | `--color-primary` |
| Status: running | `rgba(0, 255, 136, 0.1)` | `--color-success` |
| Status: stopped | `rgba(255, 68, 68, 0.1)` | `--color-error` |
| Status: pending | `rgba(255, 184, 0, 0.1)` | `--color-warning` |
| Version | `--color-bg-tertiary` | `--color-text-secondary` |

---

## Agent Status Indicator

```
width: 8px
height: 8px
border-radius: 50%
```
- Running: `--color-success`, pulse animation (scale 1 → 1.6, opacity 1 → 0)
- Degraded: `--color-warning`, slow pulse
- Stopped: `--color-error`, static
- Idle: `--color-text-tertiary`, static
- Thinking: `--color-primary`, fast pulse

---

## Navigation

### Sidebar
```
background: --color-bg-secondary
width: 240px (expanded), 64px (collapsed)
border-right: 1px solid --color-border
```

### Top Bar
```
background: --color-bg-primary
height: 56px
border-bottom: 1px solid --color-border
padding: 0 24px
```

### Tabs
```
border-bottom: 2px solid --color-border
```
- Active tab: border-bottom → `--color-primary`, color → `--color-text-primary`
- Inactive: color → `--color-text-secondary`
- Hover: color → `--color-text-primary`

---

## Modals / Dialogs

```
background: --color-bg-secondary
border: 1px solid --color-border
border-radius: 12px
padding: 24px
max-width: 520px
```
- Backdrop: `rgba(0, 0, 0, 0.8)`
- Header: Inter 600, `--text-lg`
- Body: Inter 400, `--text-base`, `--color-text-secondary`
- Close: Ghost icon button, top-right

---

## Terminal / Console

```
background: #05050A (darker than --color-bg-primary)
color: --color-text-primary
font: JetBrains Mono, 400, --text-sm
padding: 16px
border-radius: 6px
border: 1px solid --color-border
```
- Prompt prefix: `--color-primary`
- Error output: `--color-error`
- Success output: `--color-success`
- Dim prefix: `--color-text-tertiary`

---

## Spacing System

All spacing uses a 4px base unit:

| Token | Value | Usage |
|-------|-------|-------|
| `--space-1` | 4px | Tight icon/text gaps |
| `--space-2` | 8px | Inline element gaps |
| `--space-3` | 12px | Compact section gaps |
| `--space-4` | 16px | Default padding/gap |
| `--space-5` | 20px | Card padding |
| `--space-6` | 24px | Section gaps, modal padding |
| `--space-8` | 32px | Large section gaps |
| `--space-10` | 40px | Page-level spacing |
| `--space-12` | 48px | Hero/landing spacing |
| `--space-16` | 64px | Major layout divisions |

## Animation

| Element | Duration | Easing |
|---------|----------|--------|
| Hover states | 150ms | ease-out |
| Page transitions | 200ms | ease-in-out |
| Modal open/close | 200ms | ease-out / ease-in |
| Status pulse | 2s infinite | ease-in-out |
| Loading skeleton | 1.5s infinite | linear (shimmer) |

**Rule:** No animation over 300ms for interactive elements. Agents are fast; the UI should feel fast.
