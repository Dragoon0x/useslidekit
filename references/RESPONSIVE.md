# Responsive — Aspect Ratio Handling

## Common Aspect Ratios

| Ratio | Resolution | Where |
|-------|-----------|-------|
| **16:9** (standard) | 1920 × 1080 | Modern presentations, default |
| **16:10** | 1920 × 1200 | Some Mac external displays |
| **4:3** (legacy) | 1024 × 768 | Old projectors, some government |
| **3:2** | 2160 × 1440 | Surface devices |
| **21:9** (ultrawide) | 2560 × 1080 | Digital signage, some conferences |

## Rules

1. **Always design for 16:9.** It's the standard.
2. **If presenting on 4:3:** keep all content within the center 75% width. The sides will be letterboxed.
3. **If presenting on ultrawide:** content stretches or gets pillarboxed. Center-align critical content.
4. **Never set up a 4:3 template for a 16:9 projector** — the content will be stretched horizontally.

## Safe Zone for Multi-Ratio

If the deck might be shown on both 16:9 and 4:3:

```
16:9 slide (1920 × 1080)
┌──────────────────────────────────┐
│         ┌──────────────┐         │
│  unsafe │   SAFE ZONE  │ unsafe  │
│  12.5%  │     75%      │  12.5%  │
│         │  1440 × 1080 │         │
│         └──────────────┘         │
└──────────────────────────────────┘
```

Keep all critical content (text, charts, key visuals) within the center 1440 × 1080
area. This is the overlap zone that renders correctly on both ratios.

## Text Size Scaling

When switching between ratios, text doesn't scale automatically. Check:

| If designed at 16:9 | Shown at 4:3 | What Happens |
|--------------------|-------------|-------------|
| 36pt title | 36pt title | OK — text doesn't change |
| Right-aligned content | Still right-aligned | May be cut off if near edge |
| Full-width chart | Full-width chart | OK in center safe zone |
| Side margins at 0.5" | 0.5" relative to new width | Proportionally wider |

## Vertical Center

When aspect ratio changes, vertical center shifts. For centered content:
- Use absolute center of the slide (50% × 50%)
- Don't rely on "looks centered" — calculate it
- Account for the title zone: visual center is slightly below mathematical center
  (40% from top, not 50%, because the title takes up the top 15-20%)
