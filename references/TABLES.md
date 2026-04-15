# Table Design for Presentations

## When to Use a Table vs a Chart

| Use a table when... | Use a chart when... |
|--------------------|-------------------|
| Exact values matter | Patterns/trends matter |
| Reader needs to look up specific cells | Audience needs to grasp shape at a glance |
| Comparing 2-4 items on 3-5 dimensions | Comparing magnitudes or changes over time |
| Data has mixed types (text + numbers) | Data is all numeric |

## Table Rules

### Structure
| Property | Rule |
|----------|------|
| Maximum rows | 6-8 for live presentation, 12-15 for async |
| Maximum columns | 4-5 for live, 6-8 for async |
| Column headers | Bold, 16-18pt, background tinted |
| Cell text | 14-16pt, left-aligned for text, right-aligned for numbers |
| Row height | 36-48px minimum (touch-friendly even on screen) |
| Column width | Proportional to content, never squeeze |

### Visual Treatment
| Property | Value |
|----------|-------|
| Header background | Accent color at 10-15% opacity |
| Row striping | Alternate rows at 3-5% opacity of accent |
| Border | 1px, text-secondary color at 20% opacity |
| Outer border | None (borderless tables look more modern) |
| Cell padding | 12-16px horizontal, 8-12px vertical |
| Highlighted row | Accent background at 10% opacity |
| Highlighted cell | Bold text + accent color |

### Number Formatting in Tables

| Type | Format | Example |
|------|--------|---------|
| Currency | $X.XM or $X,XXX | $4.2M, $1,250 |
| Percentage | X.X% (1 decimal) | 34.2% |
| Large numbers | X.XK / X.XM / X.XB | 2.3M users |
| Dates | Mon DD or YYYY-MM-DD | Apr 12 or 2026-04-12 |
| Negative | Red color + minus sign | -12.3% |
| Change | ↑/↓ arrow + value | ↑ 34% |
| N/A | Em dash (—) | — |

### Comparison Tables

For "us vs them" or "before vs after":
- Our column: accent background, bold values
- Their column: neutral, regular weight
- Row labels: left column, bold
- Checkmarks (✓) and crosses (✗) with color
- Never more than 5-6 comparison rows
