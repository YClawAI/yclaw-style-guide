# Typography

## Font Stack

### Primary: Inter
```
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
```
- **Usage:** All UI text — body, headings, labels, buttons
- **Weights loaded:** 400 (Regular), 500 (Medium), 600 (SemiBold), 700 (Bold)
- **Variable font preferred** (Inter Variable) for weight animation support

### Monospace: JetBrains Mono
```
font-family: 'JetBrains Mono', 'Fira Code', 'Cascadia Code', monospace;
```
- **Usage:** Code blocks, agent IDs, logs, terminal output, data displays
- **Weights loaded:** 400 (Regular), 500 (Medium)

---

## Type Scale

| Token | Size | Line Height | Weight | Usage |
|-------|------|-------------|--------|-------|
| `--text-xs` | 0.75rem (12px) | 1rem (16px) | 400 | Badges, timestamps, fine print |
| `--text-sm` | 0.875rem (14px) | 1.25rem (20px) | 400 | Body small, labels, meta |
| `--text-base` | 1rem (16px) | 1.5rem (24px) | 400 | Body text, inputs, list items |
| `--text-lg` | 1.125rem (18px) | 1.75rem (28px) | 500 | Subheadings, emphasized body |
| `--text-xl` | 1.25rem (20px) | 1.75rem (28px) | 600 | Card titles, section headers |
| `--text-2xl` | 1.5rem (24px) | 2rem (32px) | 600 | Page section headers |
| `--text-3xl` | 1.875rem (30px) | 2.25rem (36px) | 700 | Page titles |
| `--text-4xl` | 2.25rem (36px) | 2.5rem (40px) | 700 | Hero headings |
| `--text-5xl` | 3rem (48px) | 1 | 700 | Landing hero only |

## Heading Styles

- All headings use Inter with `font-weight: 700`
- Letter-spacing: `-0.02em` on `--text-2xl` and above
- Bottom margin: 0.5em (unless in a card header, then 0)
- Never use all-caps for headings (use `--text-sm` + `font-weight: 600` + `text-transform: uppercase` + `letter-spacing: 0.05em` for label-style headers)

## Monospace Usage

```
font-family: 'JetBrains Mono', monospace;
font-size: 0.875rem (14px);
line-height: 1.5;
```

Used for:
- Agent IDs (e.g., `architect-prod-01`)
- Log output
- Code snippets and blocks
- Terminal/console interfaces
- Data tables with technical content

## Readability Rules

1. **Max line length:** 72 characters for body text, 88 for code
2. **Paragraph spacing:** 1em between paragraphs
3. **No orphans/widows:** Single words on last line = reflow
4. **Link styling:** Underline on hover only. Primary color. `font-weight: 500`.
5. **Code in text:** Use `` `backticks` `` with `0.2em` horizontal padding, `--color-bg-tertiary` background
