# Modernism

Also asked for as: modernist poster, early modern design, form follows function.

A broad movement of the early to mid 20th century that dropped historical ornament in favour of plain form, open space and rational order.

## Signature
1. A picture reduced to flat planes, arcs and parallel lines.
2. Two strong colours plus black on white or cream.
3. Bold cropping and dramatic perspective: stairs, roofs, horizons.
4. Small, quiet sans text placed as one more shape.

## Use it for
Good for: architecture, exhibitions, books, city guides, engineering, corporate identity.
Avoid for: cute, nostalgic or highly decorated subjects.

## Colours
| Role | Hex | Share |
|---|---|---|
| Cream | `#F5EFDF` | 45% |
| Cobalt | `#0F4CBA` | 25% |
| Black | `#121212` | 20% |
| Warm spot | `#EBA36B` or `#D8301F` | 10% |

## Typography
- Display: Work Sans or Archivo 600; fallback `"Akzidenz-Grotesk", "Helvetica Neue", Arial, sans-serif`. Modest sizes: the picture leads.
- Body: Work Sans 400, 17px, line height 1.55.
- A single line of small capitals with 0.12em tracking suits captions.

## Layout
One large abstract composition takes two thirds or more. Text sits in a calm margin, aligned to an edge inside the picture. Asymmetrical balance with open space.

## Shapes and effects
Overlapping circles and rectangles, bands of parallel lines for water, sky or steps, hard shadows drawn as shapes. Everything flat. No texture, bevel or gradient.

## Imagery
Buildings, bridges, landscapes and objects simplified to planes. Light is shown by splitting an object into a light plane and a dark plane.

## CSS
```css
:root {
  --bg: #F5EFDF; --surface: #FFFFFF; --text: #121212;
  --primary: #0F4CBA; --on-primary: #FFFFFF; --secondary: #121212; --accent: #EBA36B;
  --font-display: "Work Sans", "Helvetica Neue", Arial, sans-serif;
  --font-body: "Work Sans", "Helvetica Neue", Arial, sans-serif;
  --radius: 0; --border: 0 solid #121212; --shadow: none;
}
.lines { background: repeating-linear-gradient(0deg, var(--primary) 0 5px, transparent 5px 13px); }
.plane { background: var(--text); clip-path: polygon(0 40%, 100% 0, 100% 22%, 0 72%); }
.sun { width: 34%; aspect-ratio: 1; border-radius: 50%; background: var(--accent); }
```

## Do and don't
- Do abstract a real subject, so the viewer can still name it.
- Do use line patterns to create a middle tone.
- Don't add ornament or a decorative typeface.
- Don't let the headline overpower the picture.

## Accessibility
White on cobalt and black on cream pass. The peach accent is for shapes only. Dense stripes can shimmer, so keep them away from text.

## Tell it apart
- Swiss leads with type and grid; Modernism leads with an abstract picture.
- Minimalism would keep one shape; Modernism composes several.
- Mid-Century Modern is warmer, curvier and friendlier.
