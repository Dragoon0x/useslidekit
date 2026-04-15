# Accessibility — Inclusive Presentation Design

## WCAG for Presentations

### Contrast Requirements

| Element | Minimum Ratio | Standard |
|---------|--------------|----------|
| Body text on background | 4.5:1 | WCAG AA |
| Large text (24pt+) on background | 3:1 | WCAG AA |
| Headings on background | 3:1 | WCAG AA |
| Chart data labels | 3:1 | WCAG AA |
| UI elements (buttons, links) | 3:1 | WCAG 2.1 |
| Data in charts (fill vs background) | 3:1 | Best practice |
| Decorative elements | No requirement | — |

### Color Blindness

8.5% of men and 0.5% of women have some form of color vision deficiency.

| Type | Affects | Prevalence | What They Can't See |
|------|---------|-----------|-------------------|
| Protanopia | Red perception | 1.3% of men | Red appears dark/black |
| Deuteranopia | Green perception | 1.2% of men | Green appears brownish |
| Tritanopia | Blue perception | 0.01% | Blue appears green, yellow appears pink |
| Achromatopsia | All color | 0.003% | Everything is greyscale |

### Rules for Color-Safe Design

1. **Never use color alone to convey meaning.** Add shape, pattern, or text label.
2. **Red/green together is never accessible.** Use blue/orange instead.
3. **In charts:** Use direct labels + color. Never rely on a color-coded legend only.
4. **Test with a greyscale filter.** If two elements become indistinguishable, add a secondary differentiator.
5. **Safe color pairs that work for all types:**
   - Blue (#2563EB) + Orange (#EA580C)
   - Purple (#7C3AED) + Yellow (#EAB308)
   - Dark blue (#1E3A5F) + Light blue (#BAE6FD)
   - Black (#171717) + White (#F5F5F5)

### Cognitive Load

| Principle | Rule | Maximum |
|-----------|------|---------|
| Miller's Law | Working memory holds 7±2 items | 5-7 items per slide |
| Dual Channel | Visual + verbal processed separately | Don't read the slide aloud |
| Contiguity | Related elements must be visually close | Label on the data, not in a legend |
| Redundancy | Don't show the same text on screen AND narrate it | Slide ≠ script |
| Signaling | Highlight what matters, dim what doesn't | One accent color for emphasis |

### Font Accessibility

| Font Property | Rule |
|--------------|------|
| Minimum size | 18pt for body, 12pt absolute minimum for anything |
| Font weight | 400+ for body text (never 300/light on slides) |
| All caps | Headlines only, never body text (harder to read) |
| Italic | Emphasis only, never full paragraphs |
| Underline | Links only, never for emphasis (confuses with hyperlink) |
| Line spacing | 1.3+ for body text, 1.1+ for headings |
| Letter spacing | Never negative on text smaller than 24pt |

### Alt Text for Charts

Every chart must have a text equivalent for screen readers:

```
"Bar chart showing Q3 revenue at $4.2M (blue), Q2 at $3.1M (grey),
and Q1 at $2.8M (grey). Q3 represents a 35% increase over Q2."
```

Pattern: "[Chart type] showing [what data] at [key values]. [The insight]."

### Cognitive Accessibility Checklist

- [ ] One idea per slide
- [ ] Assertion headline tells the point without reading the body
- [ ] No jargon without definition
- [ ] Numbers have context ("$4.2M, up 35%" not just "$4.2M")
- [ ] Visual hierarchy guides the eye (big → medium → small)
- [ ] Consistent layout helps prediction (similar slides look similar)
- [ ] Transitions don't cause motion sickness (use cut or fade only)
