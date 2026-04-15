# Design System — Projection-Aware Precision

## §1 Typography for Presentations

Presentation typography is NOT web typography. The rules are fundamentally different because
of viewing distance, projection quality, and cognitive load during live speaking.

### Font Size by Element (Live Presentation)

| Element | Size | Weight | Letter-Spacing | Line-Height |
|---------|------|--------|---------------|-------------|
| Slide title | 36-44pt | 700 | -0.02em | 1.1 |
| Subtitle / kicker | 20-24pt | 500 | 0 | 1.2 |
| Body text | 18-24pt | 400 | 0 | 1.4 |
| Bullet text | 18-22pt | 400 | 0 | 1.4 |
| Data callout (big number) | 60-96pt | 700 | -0.03em | 1.0 |
| Data label | 14-16pt | 400 | +0.02em | 1.3 |
| Caption / source | 12-14pt | 400 | +0.01em | 1.3 |
| Footer / page number | 10-12pt | 400 | +0.02em | 1.3 |

### The Distance Rule

Minimum font size = viewing distance (in feet) / 2, in points.

| Viewing Context | Distance | Min Body Font |
|----------------|----------|---------------|
| Laptop screen | 2 feet | 12pt |
| Shared screen (meeting room) | 6-10 feet | 18pt |
| Small conference room | 10-15 feet | 22pt |
| Conference stage | 20-40 feet | 28pt |
| Auditorium | 40-80 feet | 36pt |

### Character Count Per Line

Web: 65 characters. Presentations: **30-40 characters** maximum.

People don't read slides. They glance. Short lines = faster processing.
If a line exceeds 40 characters, rewrite or split into two lines.

### Font Pairing

| Heading | Body | Feel |
|---------|------|------|
| **Inter** | Inter | Clean tech |
| **Space Grotesk** | Inter | Modern edge |
| **Playfair Display** | Source Sans 3 | Editorial authority |
| **Instrument Serif** | Libre Franklin | Premium minimal |
| **Geist Sans** | Geist Sans | Developer-focused |
| **Plus Jakarta Sans** | Plus Jakarta Sans | Friendly SaaS |

Rule: One typeface for the entire deck is fine. Two maximum. Never three.

## §2 Color — Projection-Aware

### The Projector Problem

Projectors reflect light off a surface. Screens emit light directly. This means:

| Property | Screen | Projector | Implication |
|----------|--------|-----------|-------------|
| Black | True black (#000) | Dark grey (ambient light) | Dark bg looks washed on projector |
| White | Bright white (#FFF) | Bright white | Light bg works but glares |
| Saturation | Full range | Reduced 15-30% | Bump saturation +15% for projector |
| Contrast ratio | Full range | Reduced ~30% | Need higher contrast for projector |
| Pastels | Visible | Nearly invisible | Avoid pastels for projected content |
| Thin text | Readable | Blurred/unreadable | Use 500+ weight for projected text |

### Palette by Viewing Context

**For screens (shared screen, laptop, async):**
| Role | Hex | Usage |
|------|-----|-------|
| Background | `#FFFFFF` | Light theme default |
| Surface | `#F8FAFC` | Card/section background |
| Text primary | `#0F172A` | Headings, body |
| Text secondary | `#64748B` | Captions, sources |
| Accent | `#2563EB` | Emphasis, links, data |
| Positive | `#059669` | Success, growth |
| Negative | `#DC2626` | Alert, decline |

**For projectors (conference, large room):**
| Role | Hex | Usage |
|------|-----|-------|
| Background | `#0F172A` | Dark for contrast |
| Surface | `#1E293B` | Subtle section separation |
| Text primary | `#F1F5F9` | Not pure white (halation) |
| Text secondary | `#94A3B8` | Captions, sources |
| Accent | `#60A5FA` | Lighter blue for visibility |
| Positive | `#34D399` | Brighter green for dark bg |
| Negative | `#F87171` | Brighter red for dark bg |

### Color Rules

1. **2-3 colors maximum.** One dominant (60%), one supporting (30%), one accent (10%).
2. **Never use yellow text on any background.** Unreadable at distance.
3. **Never use thin (300 weight) text on projectors.** It disappears.
4. **Test at 50% brightness.** If unreadable, increase contrast.
5. **Red/green together = inaccessible.** 8% of men are colorblind. Use shape + color.

## §3 Spacing & Layout

### Slide Grid

Canvas: 13.33" × 7.5" (16:9 standard)

| Zone | Measurement | Rule |
|------|------------|------|
| Safe margin (all sides) | 0.5" (48px) | Nothing in this zone |
| Title zone | Top 0.5" to 1.5" | Title lives here |
| Content zone | 1.5" to 6.5" from top | Main content |
| Footer zone | Bottom 0.5" | Page number, source, logo |
| Column gutter | 0.3"-0.5" | Space between columns |
| Element spacing | 0.3" minimum | Between any two elements |

### Layouts

| Layout | When | Proportions |
|--------|------|------------|
| Full bleed | Hero slides, single image | Content fills entire slide |
| Center stage | Key statistic, quote | Centered, 60% width |
| Split (50/50) | Text + image | Left text, right visual |
| Split (40/60) | Text + large visual | Narrower text, wider image |
| Grid (2×2) | Comparison, 4 points | Equal quadrants |
| Grid (3×1) | Three pillars, features | Three equal columns |
| Stack | Sequential points | Vertical stack with spacing |

### Spacing Scale

Base unit: 12px (0.125")

```
0.125" (12px)  — tight: between label and value
0.25"  (24px)  — compact: between related items
0.375" (36px)  — default: between content blocks
0.5"   (48px)  — comfortable: between sections
0.75"  (72px)  — spacious: major section breaks
1.0"   (96px)  — dramatic: before/after key slides
```

## §4 Visual Elements

### Icon Usage
- 24-32px for inline icons
- 48-64px for feature/category icons
- Always use a colored circle or square background behind icons
- Match icon weight to body text weight (stroke vs filled)

### Image Treatment
- Full bleed or contained with 8px radius
- Never stretch — maintain aspect ratio
- Add 60% dark overlay for text on image
- Minimum resolution: 1920×1080 for full-bleed

### Shape Language
- Rounded rectangles: 8px radius (consistent everywhere)
- Lines: 2px weight for dividers, 3px for emphasis
- No decorative shapes that don't contain information
