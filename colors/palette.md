# Color Palette

| Token | Hex | RGB | Role |
|---|---|---|---|
| `--sf-abyss` | `#0a1628` | 10, 22, 40 | Primary background |
| `--sf-deep` | `#0f2347` | 15, 35, 71 | Surfaces, cards, panels |
| `--sf-cyan` | `#22d3ee` | 34, 211, 238 | Primary accent, links, CTAs |
| `--sf-cyan-dark` | `#06b6d4` | 6, 182, 212 | Hover states, gradients |
| `--sf-frost` | `#e6f1ff` | 230, 241, 255 | Main text on dark |
| `--sf-sky` | `#7dd3fc` | 125, 211, 252 | Secondary text, labels |

## CSS variables

```css
:root {
  --sf-abyss: #0a1628;
  --sf-deep: #0f2347;
  --sf-cyan: #22d3ee;
  --sf-cyan-dark: #06b6d4;
  --sf-frost: #e6f1ff;
  --sf-sky: #7dd3fc;
  --sf-gradient: linear-gradient(135deg, #22d3ee 0%, #06b6d4 100%);
}
```

## Accessibility

- `#e6f1ff` on `#0a1628` and `#22d3ee` on `#0a1628` both exceed WCAG AA contrast for normal text.
- Do not place cyan text on light backgrounds; use `#0f2347` instead.
