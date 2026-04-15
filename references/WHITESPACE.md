# Whitespace — The Most Underused Design Tool

## Why Whitespace Matters More on Slides

On a webpage, the reader controls the pace. They scroll, they skim, they pause.
On a slide, the audience has 3-5 seconds before the speaker moves on. Whitespace
is what makes that 3-second scan possible. Dense slides don't just look bad — they
fail at their job.

## The 30% Rule

Minimum 30% of every slide must be whitespace. Not background color (that counts
as visual area if it has a pattern or gradient). Actual empty space.

### How to Measure

Draw a bounding box around every content element on the slide (title, body, chart,
image, footer). Calculate the total area of those boxes. If they exceed 70% of the
slide area, the slide is too dense.

### Quick Test

If you can't comfortably fit your thumb between any two content blocks (at slide
scale on a laptop), the spacing is too tight.

## Whitespace Hierarchy

Spacing creates grouping. Larger gaps signal separation. Smaller gaps signal belonging.

| Relationship | Spacing | Example |
|-------------|---------|---------|
| Same group | 8-12px | Label and its input, chart title and chart |
| Related items | 16-24px | Bullets in a list, items in a grid |
| Separate sections | 32-48px | Title block to body, body to footer |
| Major divisions | 64-96px | Between two independent content areas |

### The Proximity Principle

Elements that are closer together are perceived as related.

```
WRONG:
  Title                    ← 40px gap
  Subtitle                 ← 40px gap (same as title-body)
  Body text                ← subtitle seems unrelated to title

RIGHT:
  Title                    ← 12px gap (tight = belongs together)
  Subtitle                 ← 36px gap (wider = separate from body)
  Body text                ← body is a distinct block
```

## Margin Specifications

| Edge | Minimum | Recommended | Comfortable |
|------|---------|-------------|-------------|
| Top | 0.4" (38px) | 0.5" (48px) | 0.75" (72px) |
| Bottom | 0.4" (38px) | 0.5" (48px) | 0.6" (58px) |
| Left | 0.5" (48px) | 0.75" (72px) | 1.0" (96px) |
| Right | 0.5" (48px) | 0.75" (72px) | 1.0" (96px) |

Left/right margins should be wider than top/bottom because horizontal scanning
is more natural than vertical scanning.

## Whitespace Anti-Patterns

| Pattern | Problem | Fix |
|---------|---------|-----|
| Uniform spacing everywhere | No visual hierarchy | Vary: tight within groups, wide between |
| Filling empty space with decoration | Noise without information | Let it breathe |
| Text touching the slide edge | Feels cramped, gets cropped | Maintain safe margins |
| Equal margins on all sides | Doesn't account for scanning | Wider left/right margins |
| No space between title and body | Title merges with content | 24-36px gap minimum |

## Breathing Slides

Every 3-4 content slides, insert a breathing slide: a slide with dramatically more
whitespace than usual. Types:

| Breathing Slide | Content | Whitespace Coverage |
|----------------|---------|-------------------|
| Big number | One stat, centered | 80-90% |
| Quote | One sentence, attributed | 75-85% |
| Full-bleed image | Image only, no text | 0% text, 100% visual |
| Section divider | Section number + title | 85-90% |
| Single question | One provocative question | 85-90% |

These slides give the audience's working memory a chance to process and consolidate
what they just learned. Without them, everything blurs together.
