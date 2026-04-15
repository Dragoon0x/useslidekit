# Number Formatting — Precision on Slides

## Display Rules

| Value Range | Format | Example |
|------------|--------|---------|
| 0-999 | Full number | 847 |
| 1,000-9,999 | Comma separated | 4,231 |
| 10,000-999,999 | X.XK | 42.3K |
| 1,000,000-999,999,999 | X.XM | 4.2M |
| 1,000,000,000+ | X.XB | 1.3B |
| Dollars < $1M | $X,XXX | $4,231 |
| Dollars $1M+ | $X.XM | $4.2M |
| Dollars $1B+ | $X.XB | $1.3B |
| Percentages | X.X% (1 decimal max) | 34.2% |
| Percentages (big callout) | XX% (no decimal) | 34% |
| Ratios | X.X:1 | 3.2:1 |
| Multipliers | X.Xx | 2.5x |
| Time periods | Xh Xm or X hours | 6.3 hours |
| Dates | Mon DD, YYYY | Apr 12, 2026 |
| Date ranges | Mon DD – Mon DD | Apr 1 – Apr 30 |

## Alignment

| Context | Alignment |
|---------|-----------|
| Currency in tables | Right-aligned, decimal-aligned |
| Percentages in tables | Right-aligned |
| Numbers in body text | Inline (no special alignment) |
| Big stat callouts | Center-aligned |
| Axis labels | Center on the tick mark |
| Data labels on charts | Directly above/beside the data point |

## Change Indicators

| Direction | Symbol | Color | Example |
|-----------|--------|-------|---------|
| Increase (good) | ↑ or ▲ | Positive (green) | ↑ 34% |
| Increase (bad) | ↑ or ▲ | Negative (red) | ↑ $2.3M cost |
| Decrease (good) | ↓ or ▼ | Positive (green) | ↓ 12% churn |
| Decrease (bad) | ↓ or ▼ | Negative (red) | ↓ 18% revenue |
| No change | → or — | Neutral (grey) | → 0% |

Always use direction + color + context. Never color alone (accessibility).

## Precision Rules

| Context | Decimal Places |
|---------|---------------|
| Percentages on slides | 0-1 |
| Currency on slides | 0 (use M/B) |
| Ratios | 1 |
| Growth rates | 1 |
| Scientific data | 2 |
| Axis labels | 0-1 |
| Data table cells | 1-2 |

**The precision test:** Does the extra decimal place change the audience's understanding?
If "34%" and "34.2%" lead to the same conclusion → use "34%."

## Context Rules

Never show a number without context:

| Without Context | With Context |
|----------------|-------------|
| $4.2M | $4.2M ARR (↑ 34% YoY) |
| 2,400 | 2,400 daily active users |
| 73% | 73% customer retention (industry avg: 61%) |
| 3.2x | 3.2x ROI in 90 days |

Pattern: **[Number] [unit] ([comparison or change])**

## Currency Symbols

| Currency | Symbol Position | Example |
|----------|----------------|---------|
| USD | Before, no space | $4.2M |
| EUR | Before, no space | €3.1M |
| GBP | Before, no space | £2.8M |
| JPY | Before, no space | ¥450M |
| Other | After, with space | 4.2M SEK |

## Large Number Readability

| Hard to Read | Easy to Read |
|-------------|-------------|
| 4200000 | 4.2M |
| $4,231,892 | $4.2M |
| 34.2857142% | 34.3% |
| 1.23456789x | 1.2x |
| 2026-04-12T14:30:00Z | Apr 12, 2:30 PM |
