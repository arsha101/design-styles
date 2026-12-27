# Minimalism

Also asked for as: minimal, less is more, clean and simple.

Design stripped to what the message cannot live without. Space is the main material.

## Signature
1. At least 65% of the surface is empty.
2. One focal element, exact in size and position.
3. One typeface, two sizes, two weights at most.
4. One accent colour used once, or none.

## Use it for
Good for: portfolios, product pages, galleries, stationery, reading, focused tools.
Avoid for: festivals, sales with many offers, products whose value is abundance.

## Colours
| Role | Hex | Share |
|---|---|---|
| Soft white | `#F6F5F1` | 85% |
| Ink | `#1A1A1A` | 12% |
| Single accent | `#D6402B` | 3% |

For a dark version, swap to `#121212` with `#EDEDED`. Avoid several greys.

## Typography
- Display and body: DM Sans or Manrope; fallback `"Helvetica Neue", Arial, sans-serif`.
- Display 500 at 32 to 64px, tracking -0.02em. Body 400 at 17px, line height 1.65.
- Quiet confidence comes from exact spacing, so use one spacing unit (8px) everywhere.

## Layout
Place the focal element off-centre or exactly centred, never nearly centred. Keep margins of 8 to 12% of the width. Group all text in one place. If an element can be removed without losing meaning, remove it.

## Shapes and effects
One or two pure forms: a circle, a line, a folded plane. Hairlines only when spacing cannot separate. No shadows, gradients, icons as decoration, or cards around everything.

## Imagery
A single object on a plain ground, or a figure built from three to five flat blocks. Plenty of air around it.

## CSS
```css
:root {
  --bg: #F6F5F1; --surface: #FFFFFF; --text: #1A1A1A;
  --primary: #1A1A1A; --on-primary: #F6F5F1; --secondary: #6B6A66; --accent: #D6402B;
  --font-display: "DM Sans", "Helvetica Neue", Arial, sans-serif;
  --font-body: "DM Sans", "Helvetica Neue", Arial, sans-serif;
  --radius: 0; --border: 1px solid #1A1A1A; --shadow: none;
}
.page { min-height: 100vh; padding: 10vw; display: grid; align-content: space-between; }
.focus { width: 22vmin; aspect-ratio: 1; border-radius: 50%; background: var(--accent); }
.button { border: 0; border-bottom: var(--border); background: none; padding: 8px 0; font: 500 17px var(--font-body); }
```

## Do and don't
- Do spend the effort on one relationship: object to edge, title to object.
- Do keep necessary information; missing prices or dates are not minimal, just missing.
- Don't shrink text or make it pale grey to look refined.
- Don't fill the empty space later.

## Accessibility
Keep body text at 16px or more and at full ink colour. Bare controls still need a visible focus ring and a clear label.

## Tell it apart
- Luxury Minimal adds rich materials, serif type and mood lighting.
- Cyberminimalism adds one glow or fine technical marks.
- Vector Minimalism is about flat illustration and icons, not empty space.
- Swiss carries more information on a visible grid.
