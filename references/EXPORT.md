# Export — Multi-Format Output

## Format Selection

| Need | Format | Tool |
|------|--------|------|
| Present live | .pptx | Anthropic built-in PPTX skill (pptxgenjs) |
| Browser presentation | .html | Single HTML file with slide navigation |
| Print / email | .pdf | Export from PPTX via LibreOffice or Playwright |
| Async sharing | .pdf or .html | Self-contained, no presenter needed |

## PPTX Export (Primary)

Use Anthropic's built-in PPTX skill for file generation. This skill (useSlideKit)
handles content strategy and design precision. The built-in skill handles file creation.

Handoff checklist before invoking PPTX skill:
- [ ] All slide content finalized
- [ ] Assertion headlines written
- [ ] Layout type specified per slide
- [ ] Color palette defined (hex values)
- [ ] Font pairing selected
- [ ] Speaker notes written
- [ ] Data viz specifications ready

## HTML Export

Single self-contained HTML file for browser presentation:
- Keyboard navigation (arrows, space)
- Slide counter
- Responsive scaling
- Print CSS for PDF fallback
- No external dependencies
- Under 100KB total

## PDF Export

```bash
# From PPTX via LibreOffice
soffice --headless --convert-to pdf presentation.pptx

# From HTML via Playwright
npx playwright screenshot presentation.html --viewport-size=1920,1080 --full-page
```

## Async Adaptation

When exporting for async reading (email, Slack, pre-read):
1. Increase word count per slide (60-100 words)
2. Add context that the speaker would normally provide
3. Remove all animations (static export)
4. Add page numbers
5. Include an executive summary as slide 2
