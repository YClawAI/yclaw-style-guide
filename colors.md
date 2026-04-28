# Colors

## Philosophy
Dark-first, high contrast, cyberpunk-adjacent without being a neon disaster. Use cyan as the hero accent, purple for depth, and a tight grayscale for structure.

---

## Primary Palette

| Token | Hex | HSL | Usage |
|-------|-----|-----|-------|
| `--color-primary` | `#00F0FF` | 186° 100% 50% | Primary CTA, active states, brand accent |
| `--color-primary-hover` | `#33F3FF` | 186° 100% 60% | Hover state for primary elements |
| `--color-primary-muted` | `#006670` | 186° 100% 22% | Subtle primary backgrounds, badges |
| `--color-secondary` | `#7B2FFF` | 268° 100% 59% | Secondary accent, gradients, highlights |
| `--color-secondary-hover` | `#9555FF` | 268° 100% 66% | Hover state for secondary elements |
| `--color-secondary-muted` | `#3B1678` | 268° 100% 28% | Subtle secondary backgrounds |

## Neutral Palette (Dark)

| Token | Hex | Usage |
|-------|-----|-------|
| `--color-bg-primary` | `#0A0A0F` | Main background |
| `--color-bg-secondary` | `#12121A` | Cards, panels, elevated surfaces |
| `--color-bg-tertiary` | `#1A1A24` | Hover states, active cards |
| `--color-bg-input` | `#0D0D14` | Input fields, textareas |
| `--color-border` | `#2A2A3A` | Default borders, dividers |
| `--color-border-hover` | `#3A3A50` | Hovered borders |
| `--color-border-active` | `#00F0FF` | Focused/active borders (primary) |

## Text

| Token | Hex | Usage |
|-------|-----|-------|
| `--color-text-primary` | `#F0F0F5` | Body text, headings |
| `--color-text-secondary` | `#8888A0` | Subtitles, descriptions, meta |
| `--color-text-tertiary` | `#555570` | Placeholders, disabled text |
| `--color-text-inverse` | `#0A0A0F` | Text on primary/secondary backgrounds |

## Semantic

| Token | Hex | Usage |
|-------|-----|-------|
| `--color-success` | `#00FF88` | Running, healthy, passed |
| `--color-warning` | `#FFB800` | Degraded, warning, pending |
| `--color-error` | `#FF4444` | Failed, stopped, critical |
| `--color-info` | `#00CCFF` | Neutral status, informational |

## Gradients

### Hero Gradient (primary → secondary)
```
background: linear-gradient(135deg, #00F0FF 0%, #7B2FFF 100%);
```

### Surface Gradient (subtle depth)
```
background: linear-gradient(180deg, #12121A 0%, #0A0A0F 100%);
```

### Glow (for active agents, notifications)
```
box-shadow: 0 0 20px rgba(0, 240, 255, 0.3);
```

## Agent Status Colors

| Status | Color | Usage |
|--------|-------|-------|
| Running | `#00FF88` | Agent operational |
| Degraded | `#FFB800` | Partial functionality |
| Stopped | `#FF4444` | Agent down |
| Idle | `#8888A0` | Agent waiting for work |
| Thinking | `#00F0FF` | Agent processing (pulse animation) |

## Opacity Scale
- Hover overlay: 8% white
- Pressed overlay: 12% white  
- Disabled: 40% opacity on entire element
- Backdrop: 80% black for modals/overlays
