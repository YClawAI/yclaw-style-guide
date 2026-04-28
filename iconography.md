# Iconography

## Icon Library
**Lucide** — primary icon set. Clean, consistent, MIT-licensed. 1400+ icons.

## Icon Sizing

| Size | Value | Usage |
|------|-------|-------|
| xs | 12px | Badges, status dots context |
| sm | 16px | Inline with body text, list items |
| md | 20px | Button icons, nav items, default |
| lg | 24px | Feature icons, empty states |
| xl | 32px | Hero features, marketing |

## Usage Rules

1. **Stroke width:** 2px (Lucide default)
2. **Color:** Inherit from parent text color unless semantic (status icons use status colors)
3. **Never use fill icons** — stroke only for UI. Fill reserved for brand mark only.
4. **Icon + text pairing:** Icons in buttons/nav always precede text with `--space-2` gap
5. **Standalone icons:** Must have an accessible label (`aria-label` or sibling text)

## Semantic Icon Mapping

| Concept | Icon | Notes |
|---------|------|-------|
| Agents | `bot`, `cpu`, `network` | Context-dependent |
| Dashboard | `layout-dashboard` | Mission Control |
| Development | `terminal`, `code-2`, `git-branch` | Dev department |
| Marketing | `megaphone`, `share-2`, `trending-up` | Marketing department |
| Operations | `shield`, `server`, `activity` | Ops department |
| Finance | `dollar-sign`, `wallet`, `landmark` | Finance department |
| Settings | `settings`, `sliders-horizontal` | Configuration |
| Search | `search` | Global search |
| Notifications | `bell` | Alert feed |
| Dark mode | `moon`, `sun` | Theme toggle |

## Department Icons

| Department | Icon |
|------------|------|
| Executive | `crown` |
| Development | `code-2` |
| Marketing | `megaphone` |
| Operations | `shield-check` |
| Finance | `landmark` |
| Support | `headphones` |

## Favicon / App Icon

The YCLAW claw mark on `--color-bg-primary` background. Export at:
- `favicon.ico` (32×32)
- `apple-touch-icon.png` (180×180)
- `icon-192.png` (192×192, PWA)
- `icon-512.png` (512×512, PWA)
