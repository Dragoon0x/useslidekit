# Motion Design — Animation & Transition Rules

## When to Animate

| Audience | Animation Level |
|----------|----------------|
| Investor / Board | **None.** Cut transitions only. Animations feel unserious. |
| Conference / Talk | **Moderate.** Content reveals, chart builds. No slide transitions. |
| Internal | **None.** Speed matters more than polish. |
| Workshop | **Step-reveal.** Bullet by bullet for guided pacing. |
| Async | **None.** Static export. |

## Content Reveal Animations

Use when building a point step by step during a live presentation.

| Animation | Duration | Easing | When |
|-----------|----------|--------|------|
| Fade in | 300ms | ease-out | Default for all reveals |
| Slide up + fade | 400ms | cubic-bezier(0.16, 1, 0.3, 1) | First element on slide |
| Stagger (between items) | 150ms delay | — | Sequential bullets or grid items |
| Scale in | 250ms | cubic-bezier(0.34, 1.56, 0.64, 1) | Stat callout, big number |
| Chart build | 600ms | ease-out | Data series appearing |

## Slide Transitions

| Transition | Duration | When |
|-----------|----------|------|
| Cut (instant) | 0ms | Default. Always safe. |
| Fade | 300ms | Between major sections |
| Never: slide, push, zoom, flip, dissolve | — | These distract from content |

## The Animation Budget

Each presentation has a limited animation budget. Spend it wisely.

- **0 animations** for investor, internal, async
- **5-10 animations** total for a conference talk (not per slide — total)
- **Unlimited step-reveals** for workshop (they serve a teaching function)

## Rules

1. **Never animate decorative elements.** Only animate content that benefits from sequential reveal.
2. **Never animate slide transitions** except fade between sections.
3. **Entrance only.** No exit animations. Content appears and stays.
4. **Consistent direction.** If elements fade up, ALL elements fade up. Never mix directions.
5. **Reduced motion.** Always provide a static fallback. Some viewers have motion sensitivity.

## Chart Build Sequence

For data visualizations with multiple series:

```
1. Axes and labels appear (instant, no animation)
2. Grid lines appear (instant)
3. Primary data series builds in (600ms, ease-out)
4. Wait 500ms
5. Comparison data appears (400ms, ease-out)
6. Annotation callout fades in (300ms, ease-out)
```

This sequence guides the audience's eye: context → data → insight.
