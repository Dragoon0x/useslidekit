# Image Treatment — Crop, Overlay, Placement, Sourcing

## Aspect Ratios by Usage

| Usage | Aspect Ratio | Dimensions (px) |
|-------|-------------|-----------------|
| Full-bleed background | 16:9 | 1920 × 1080 |
| Half-slide (left or right) | 9:16 cropped to fit | 540 × 1080 |
| Card image | 3:2 | 720 × 480 |
| Square thumbnail | 1:1 | 480 × 480 |
| Banner/strip | 4:1 | 1920 × 480 |
| Portrait (team photo) | 3:4 | 360 × 480 |
| Product screenshot | 16:10 | 1600 × 1000 |

## Overlay Rules

When placing text on images, ALWAYS use an overlay to ensure readability.

| Overlay Type | Opacity | When |
|-------------|---------|------|
| Dark gradient (bottom) | 60-80% | Text at bottom of image |
| Dark solid | 50-60% | Text centered on image |
| Dark gradient (full) | 40-50% | Light text anywhere on image |
| Light solid | 70-80% | Dark text on light image |
| Blur (backdrop-filter) | blur(8px) + 40% dark | Modern glass effect |

### Gradient Direction

```css
/* Text at bottom */
background: linear-gradient(to top, rgba(0,0,0,0.8) 0%, transparent 60%);

/* Text at top */
background: linear-gradient(to bottom, rgba(0,0,0,0.7) 0%, transparent 50%);

/* Full coverage */
background: rgba(0,0,0,0.5);
```

## Image Quality Requirements

| Context | Minimum Resolution | File Size Max |
|---------|-------------------|---------------|
| Full-bleed | 1920 × 1080 (2MP) | 2MB |
| Half-slide | 960 × 1080 | 1MB |
| Card/thumbnail | 720 × 480 | 500KB |
| Icon/logo | 256 × 256 (vector preferred) | 100KB |
| Chart export | 1200 × 800 @ 2x | 500KB |

### Pixelation Test
If the image will be displayed at 1920×1080 on a projector, the source must
be at least 1920×1080. Anything smaller will pixelate. For retina/HiDPI
screens, use 2x (3840×2160) source images.

## Cropping Rules

| Crop Type | Rule |
|----------|------|
| People | Never crop at joints (wrists, elbows, knees, ankles, neck) |
| Faces | Eyes in upper third (rule of thirds) |
| Products | Full product visible with padding |
| Screenshots | Crop to the relevant UI area only, add subtle shadow |
| Landscapes | Horizon on lower or upper third, never center |
| Architecture | Keep vertical lines vertical (no perspective tilt) |

## Image Placement

| Layout | Image Position | Content Position |
|--------|---------------|-----------------|
| Split left | Left 40-50% | Right 50-60% |
| Split right | Right 40-50% | Left 50-60% |
| Background | Full slide, behind overlay | Centered or bottom-left |
| Card | Top portion of card (60% height) | Bottom portion (40%) |
| Inline | Right of text, vertically centered | Left of image |

## Screenshot Treatment

Screenshots of software/websites need treatment to look professional:

1. **Browser chrome:** Remove or simplify browser UI — show only the content
2. **Shadow:** Add `0 20px 60px rgba(0,0,0,0.15)` for floating effect
3. **Border radius:** 8-12px on the screenshot container
4. **Scale:** Show at 80-90% actual size with padding around
5. **Highlight:** Add a colored rectangle or arrow pointing to the key area
6. **Redact:** Blur or block sensitive data (PII, tokens, passwords)

## Placeholder Images

When no real image is available:

| Instead of... | Use... |
|-------------|--------|
| Stock photo of "business people" | Solid color with icon |
| Generic landscape | Solid gradient (subtle, 2-3% shift) |
| Lorem picsum | Descriptive placeholder text: "[Photo: product in use]" |
| AI-generated photo | Illustration or icon (more honest) |
