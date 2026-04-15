# Brand Adaptation — Applying Any Brand to the System

## Brand Audit Checklist

Before designing, extract these from the brand guidelines:

| Element | What to Find | Where It Lives |
|---------|-------------|----------------|
| Primary color | Main brand hex | Brand guide or website header |
| Secondary color | Supporting hex | Brand guide |
| Accent color | CTA / highlight | Brand guide or primary button |
| Background preference | Light or dark | Website default |
| Heading font | Display typeface | Brand guide or website H1 |
| Body font | Reading typeface | Brand guide or website body |
| Logo (dark bg) | White/light version | Brand assets folder |
| Logo (light bg) | Dark/color version | Brand assets folder |
| Logo minimum size | Smallest allowed | Brand guide |
| Logo clear space | Required empty space around logo | Brand guide |
| Icon style | Outlined / filled / custom | Brand guide or website |
| Border radius | Sharp / subtle / rounded | Brand guide or website buttons |
| Photography style | Abstract / people / product | Brand guide or website imagery |

## Adaptation Rules

### Colors
1. Map brand primary → Accent in COLOR-PALETTES system
2. Map brand secondary → Surface or secondary text
3. Derive text colors: on dark bg use brand-light, on light bg use brand-dark
4. Chart colors: primary, then secondary, then derived shades at ±15% lightness
5. Never use more brand colors than the brand guide specifies

### Typography
1. If brand heading font is available: use it for slide titles only
2. If brand body font is available: use it for everything else
3. If brand fonts are not available: use the closest system font (see TYPOGRAPHY-DEEP)
4. Never change the font sizes from DESIGN-SYSTEM — only change the font family

### Logo Placement

| Slide Type | Logo Position | Logo Size |
|-----------|-------------|-----------|
| Cover | Center or bottom-center | 120-200px height |
| Content slides | Bottom-right or bottom-left | 32-48px height |
| Section dividers | None | — |
| Closing slide | Center or bottom-center | Same as cover |

Rules:
- Logo on every content slide if the brand requires it (most corporate)
- Logo on cover + closing only if brand is subtle (most startups/creative)
- Never stretch, rotate, or recolor the logo
- Maintain the clear space specified in brand guidelines

### Border Radius

| Brand Style | Radius to Use |
|------------|--------------|
| Sharp / editorial | 0px everywhere |
| Subtle / corporate | 4-6px |
| Rounded / friendly | 8-12px |
| Pill / playful | 9999px on buttons, 12px on cards |

Apply consistently. Every rounded rectangle in the deck gets the same radius.

## When No Brand Guide Exists

Use these neutral defaults:
- Font: Inter for headings, Inter for body
- Colors: Cobalt palette (screen) or Midnight palette (stage)
- Radius: 8px
- Logo: top-right on cover, bottom-right on content
- Photography: minimal, use icons instead
