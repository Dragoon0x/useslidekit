# Code on Slides — Syntax, Sizing, Formatting

## When to Show Code

| Show code when... | Don't show code when... |
|------------------|----------------------|
| The audience is developers | The audience is executives |
| The code IS the point (API demo) | The concept is the point |
| 5-15 lines max | 20+ lines (use a live demo instead) |
| The syntax matters | The logic matters (use pseudocode) |

## Code Formatting Rules

### Font and Size

| Property | Value |
|----------|-------|
| Font | JetBrains Mono, Fira Code, Cascadia Code, or Consolas |
| Size (live presentation) | 20-24pt |
| Size (virtual/Zoom) | 22-26pt |
| Size (async reading) | 14-16pt |
| Line height | 1.5 (more than body text — code needs vertical breathing room) |
| Tab width | 2 spaces (saves horizontal space) |
| Max characters per line | 50 (live), 60 (async) |
| Max lines per slide | 12 (live), 18 (async) |

### Code Block Styling

| Property | Value |
|----------|-------|
| Background | `#1E293B` (dark) or `#F1F5F9` (light) |
| Text color | `#E2E8F0` (dark bg) or `#334155` (light bg) |
| Border radius | 8px |
| Padding | 24px horizontal, 20px vertical |
| Border | None (use background contrast) |
| Shadow | `0 4px 16px rgba(0,0,0,0.12)` on light slides |

### Syntax Highlighting Palette (Dark Background)

| Token | Color |
|-------|-------|
| Keywords (if, return, const) | `#C084FC` (purple) |
| Strings | `#86EFAC` (green) |
| Numbers | `#FDE68A` (yellow) |
| Functions | `#93C5FD` (blue) |
| Comments | `#64748B` (grey) |
| Types/classes | `#67E8F9` (cyan) |
| Operators | `#F1F5F9` (white) |
| Variables | `#E2E8F0` (off-white) |

### Syntax Highlighting Palette (Light Background)

| Token | Color |
|-------|-------|
| Keywords | `#7C3AED` (purple) |
| Strings | `#059669` (green) |
| Numbers | `#D97706` (amber) |
| Functions | `#2563EB` (blue) |
| Comments | `#94A3B8` (grey) |
| Types/classes | `#0891B2` (cyan) |
| Operators | `#0F172A` (dark) |
| Variables | `#334155` (dark grey) |

## Code Annotation

When explaining code on a slide:

1. **Highlight the key line(s)** with a brighter background (`rgba(255,255,255,0.08)` on dark)
2. **Add numbered callouts** (①②③) next to lines, with explanations below the code block
3. **Never show code without context** — always have a headline that says what it does
4. **Show the output** below the code if relevant (in a separate, lighter-styled block)

## Before/After Code

For refactoring or improvement slides:

| Element | Before Column | After Column |
|---------|-------------|-------------|
| Header | "Before" (grey/muted) | "After" (accent color) |
| Background | Slightly desaturated | Normal |
| Key difference | Normal text | Highlighted line + callout |
| Line count | Can be longer | Should be shorter |

## Terminal / CLI Output

| Property | Value |
|----------|-------|
| Background | `#0F172A` (near-black) |
| Text | `#22C55E` (green) or `#E2E8F0` (white) |
| Prompt symbol | `$` or `>` in muted color |
| Font | Same monospace as code blocks |
| Border radius | 8px |
| Title bar | Optional: three dots (●●●) in red/yellow/green |
