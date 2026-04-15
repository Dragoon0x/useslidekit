# Virtual Presentation Design — Zoom, Teams, Meet

## The Virtual Problem

Virtual presentations are viewed on laptop screens (13-16"), often in a window
alongside chat, email, and the speaker's video. Your slide occupies roughly
60-70% of the viewer's screen area. Everything must be larger and simpler.

## Screen vs Virtual vs Stage

| Property | Screen (1:1) | Virtual (Zoom) | Stage (projector) |
|----------|-------------|----------------|-------------------|
| Viewer distance | 2 feet | 2 feet | 20-80 feet |
| Slide area | 100% of focus | 60-70% of screen | 100% of focus |
| Competing elements | None | Video, chat, email | Speaker, stage |
| Min body font | 14pt | **22pt** | 28pt |
| Min heading font | 28pt | **32pt** | 36pt |
| Max words per slide | 60-100 | **30-40** | 25-35 |
| Animation | Any | **Minimal** | Moderate |

### Why Larger Fonts for Virtual

The slide isn't full-screen. Zoom's presentation mode shows the slide at approximately
960×540 effective pixels on a 1080p display. That's half the resolution of full-screen.
Text that's readable at 16pt full-screen becomes squinting at 16pt in a Zoom window.

## Virtual-Specific Design Rules

### Layout Adjustments

1. **Wider margins:** 0.75" minimum (the edges get cropped by some platforms)
2. **Bottom 15% is dead space:** Zoom's toolbar, reactions, and speaker video overlap the bottom
3. **No small text anywhere:** If it's below 18pt, delete it or make it bigger
4. **High contrast only:** Low-contrast elements disappear on compressed video feeds

### Color Adjustments

Video compression reduces color fidelity. Zoom, Teams, and Meet all use lossy compression.

| Avoid | Use Instead | Why |
|-------|-----------|-----|
| Subtle gradients | Solid colors | Gradients band (visible stepping) |
| Thin lines (1px) | 3px+ lines | Thin lines disappear |
| Light grey text | Darker grey or full color | Compression destroys subtle differences |
| Adjacent similar colors | High-contrast pairs | Adjacent colors bleed into each other |

### Webcam-Friendly Layouts

When the speaker's video is visible alongside slides:

- **Avoid right-aligned content** — speaker video typically overlays bottom-right
- **Key content in upper-left quadrant** — always visible regardless of layout mode
- **Dark backgrounds work better** — speaker video blends naturally into dark bg

### Screen Sharing Tips

| Platform | Gotcha |
|----------|--------|
| Zoom | "Optimize for video clip" smooths animations but adds latency |
| Teams | Slide viewer mode crops to 16:9 even if your slide is 4:3 |
| Meet | Lower compression quality — need even higher contrast |
| Webex | Significant color shift — test before presenting |

## Virtual Slide Templates

### Title Slide (Virtual)
- Title: 40-48pt, centered, upper half of slide
- Subtitle: 24pt, centered, below title
- Speaker name + event: 18pt, bottom-center (above toolbar zone)
- Background: solid dark color

### Content Slide (Virtual)
- Headline: 32-36pt, left-aligned, assertion
- Body: 22-24pt, 2-3 bullets maximum
- Visual: Right side, 40% width
- No elements in bottom 15% of slide

### Data Slide (Virtual)
- Chart occupies 70% of slide area (larger than stage presentations)
- Annotations: 18pt minimum
- Direct labels on data (no legends — they're too small)
- Source line: 14pt, top of footer zone (not bottom)
