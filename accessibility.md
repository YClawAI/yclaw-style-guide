# Accessibility

## Standard
**WCAG 2.1 Level AA** — minimum bar for all YCLAW surfaces.

---

## Color Contrast

| Element | Ratio | Status |
|---------|-------|--------|
| Body text (#F0F0F5 on #0A0A0F) | 16.5:1 | ✅ AAA |
| Secondary text (#8888A0 on #0A0A0F) | 6.1:1 | ✅ AA |
| Primary on dark (#00F0FF on #0A0A0F) | 9.2:1 | ✅ AAA |
| Inverse text (#0A0A0F on #00F0FF) | 9.2:1 | ✅ AAA |
| Error (#FF4444 on #0A0A0F) | 5.8:1 | ✅ AA |
| Warning (#FFB800 on #0A0A0F) | 9.0:1 | ✅ AAA |
| Tertiary text (#555570 on #0A0A0F) | 3.8:1 | ❌ FAIL AA |
| Tertiary on bg-secondary (#555570 on #12121A) | 3.2:1 | ❌ FAIL AA |

**Rule:** `--color-text-tertiary` (#555570) is for **non-essential** content only — placeholders, disabled states. Never for body text or critical information. If it must convey meaning, use `--color-text-secondary` minimum.

---

## Focus States

- All interactive elements must have a visible focus indicator
- Default: 2px solid `--color-primary` ring, 2px offset from element
- Never use `outline: none` without a replacement
- Focus order must follow visual layout (logical tab order)

## Keyboard Navigation

- All functionality accessible via keyboard
- Tab: forward through interactive elements
- Shift+Tab: backward
- Enter/Space: activate buttons, toggles
- Escape: close modals, dropdowns, popovers
- Arrow keys: navigate within menus, tabs, lists

## Screen Readers

- All images must have `alt` text (descriptive or empty for decorative)
- Icon-only buttons must have `aria-label`
- Status indicators must have `aria-label` + `role="status"`
- Live regions for dynamic content: `aria-live="polite"` for updates, `aria-live="assertive"` for alerts
- Page titles must be descriptive and unique per route
- Heading hierarchy must be logical (h1 → h2 → h3, no skips)

## Motion

- Respect `prefers-reduced-motion` media query
- When reduced motion is preferred: disable all animations, transitions, and pulses
- Status indicators switch to static text labels

## Touch Targets

- Minimum touch target: 44×44px (WCAG 2.5.5)
- Icon buttons that render at 36px need additional padding or a larger hit area
- Links in body text are exempt but should have adequate line height

## Testing Checklist

- [ ] All pages pass Lighthouse accessibility audit (score ≥ 90)
- [ ] Tab through entire page — every interactive element reaches and shows focus
- [ ] Test with screen reader (VoiceOver or NVDA) through critical flows
- [ ] Verify color contrast with tool (Stark, axe, or browser DevTools)
- [ ] Test at 200% browser zoom — nothing breaks, no content lost
- [ ] Test with `prefers-reduced-motion: reduce` — no animations play
