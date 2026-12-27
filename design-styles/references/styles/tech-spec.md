# Tech Spec

Also asked for as: technical data style, spec sheet, engineering UI, industrial labels.

The page looks like equipment documentation. Everything is measured, numbered and labelled.

## Signature
1. Fine visible grid with crosshairs and corner ticks.
2. Monospaced labels, codes, units and coordinates.
3. Tables and data blocks used as composition.
4. Neutral base with one signal colour.

## Use it for
Good for: hardware, developer tools, outdoor gear, science events, data products, streetwear labels.
Avoid for: romance, children, soft lifestyle.

## Colours
| Role | Hex | Share |
|---|---|---|
| Light grey | `#E6E7E4` | 60% |
| Graphite | `#17191B` | 28% |
| Mid grey | `#8E9294` | 8% |
| Signal yellow | `#E8F000` | 4% |

Dark version: graphite ground, light grey text, same signal.

## Typography
- Labels and data: IBM Plex Mono, JetBrains Mono or Space Mono, 12 to 14px; fallback `Consolas, "Courier New", monospace`.
- Display: Inter Tight or Archivo 600, 40 to 120px, tight; fallback `"Helvetica Neue", Arial, sans-serif`.
- Use tabular figures so columns align.

## Layout
12-column grid shown with hairlines. Header row with document number, revision and page. Large title, hero object with callout lines, then a specification table. Edges aligned to the pixel.

## Shapes and effects
Crosshairs, registration marks, callout lines with dots, barcodes, dimension arrows, small filled squares as status. Thin 1px lines. No shadow, gradient or rounded corner.

## Imagery
Neutral product or landscape photo in black and white under a grid, or an exploded line drawing with numbered parts.

## CSS
```css
:root {
  --bg: #E6E7E4; --surface: #F4F4F2; --text: #17191B;
  --primary: #17191B; --on-primary: #F4F4F2; --secondary: #5D6264; --accent: #E8F000;
  --font-display: "Inter Tight", "Helvetica Neue", Arial, sans-serif;
  --font-body: "IBM Plex Mono", Consolas, "Courier New", monospace;
  --radius: 0; --border: 1px solid #17191B; --shadow: none;
}
.sheet { background: linear-gradient(rgba(23,25,27,.12) 1px, transparent 1px) 0 0/80px 80px, linear-gradient(90deg, rgba(23,25,27,.12) 1px, transparent 1px) 0 0/80px 80px, var(--bg); }
.spec { width: 100%; border-collapse: collapse; font: 400 13px var(--font-body); } .spec td { border-top: var(--border); padding: 6px 0; } .spec td:last-child { text-align: right; font-variant-numeric: tabular-nums; }
.cross { width: 17px; height: 17px; background: linear-gradient(var(--text) 0 0) 50%/1px 100% no-repeat, linear-gradient(var(--text) 0 0) 50%/100% 1px no-repeat; }
.flag { background: var(--accent); color: var(--text); padding: 2px 8px; }
```

## Do and don't
- Do use real information: actual times, sizes, places.
- Do keep the signal colour for one or two things.
- Don't invent fake codes that could mislead someone; decorative numbers should be harmless.
- Don't use blue paper and white lines; that is Blueprint.

## Accessibility
Labels are often too small: 12px is the floor and essential facts should be 16px. Yellow is only a background for dark text. Mid grey is for lines, not text.

## Tell it apart
- Blueprint is a drawing on blue; Tech Spec is a data sheet.
- Surveillance tracks people in footage.
- Swiss hides its grid and avoids labels as decoration.
