# Mid-Century Modern

Also asked for as: MCM, atomic age, Eames-era, Mad Men style, 1950s modern.

The optimistic design of the 1940s to 60s: modern simplicity softened with organic curves, wood tones and wit.

## Signature
1. Soft organic shapes (boomerang, kidney, leaf) beside thin straight lines.
2. Starbursts and atomic stars.
3. Muted warm palette with teal: mustard, burnt orange, olive (`#7C7A3A`), walnut.
4. Playful cut-paper illustration, slightly misprinted: shift the thin outline 3 to 6px away from its colour fill.

## Use it for
Good for: furniture, interiors, cafes, jazz, travel posters, homeware, friendly brands.
Avoid for: futuristic tech, luxury drama, edgy youth brands.

## Colours
| Role | Hex | Share |
|---|---|---|
| Cream | `#F3E9D2` | 45% |
| Teal | `#1F6F6B` | 20% |
| Mustard | `#DDA02B` | 13% |
| Burnt orange | `#C9562B` | 12% |
| Walnut | `#3E2A1E` | 10% |

## Typography
- Display: Josefin Sans 600, or a casual script such as Yellowtail for one word (check that the word still reads clearly); fallback `Futura, "Century Gothic", sans-serif`.
- Body: Jost or Josefin Sans 400, 17px, line height 1.55.
- Bounce letters gently up and down in a short title; set each on its own shape for signage charm.

## Layout
Loose asymmetry with plenty of cream space. Overlap two or three big soft shapes, then hang small details from thin vertical lines, like a mobile. Objects stand on tapered legs.

## Shapes and effects
Boomerangs, ovals, diamonds, starbursts with 8 to 12 thin points, stacked leaf shapes. Overlaps shown as a multiplied colour. Fine lines next to flat fills. Light paper grain at most.

## Imagery
Flat illustrations of chairs, lamps, birds, cats, fruit, cocktail glasses, houses with butterfly roofs. Simple faces.

## CSS
```css
:root {
  --bg: #F3E9D2; --surface: #FBF5E6; --text: #3E2A1E;
  --primary: #1F6F6B; --on-primary: #FBF5E6; --secondary: #C9562B; --accent: #DDA02B;
  --font-display: "Josefin Sans", Futura, "Century Gothic", sans-serif;
  --font-body: "Jost", Futura, "Century Gothic", sans-serif;
  --radius: 60% 40% 55% 45% / 50% 60% 40% 50%; --border: 2px solid #3E2A1E; --shadow: none;
}
.blob { border-radius: var(--radius); mix-blend-mode: multiply; }
/* starburst: thin even lines. Add small SVG dots at the tips for an atomic star. */
.starburst { width: 120px; aspect-ratio: 1; background: repeating-conic-gradient(from -1deg, var(--text) 0 2deg, transparent 2deg 30deg); border-radius: 50%; }
.leg { width: 6px; height: 120px; background: var(--text); clip-path: polygon(0 0, 100% 0, 70% 100%, 30% 100%); }
```

## Do and don't
- Do contrast one fat soft shape with one very thin line.
- Do keep colours dusty.
- Don't use thick rainbow stripes and bubble letters; that is 70's Retro.
- Don't make everything a perfect circle or square; that is Bauhaus.

## Accessibility
Walnut on cream and cream on teal pass. Mustard is for shapes. Orange text needs large sizes.

## Tell it apart
- 70's Retro is heavier, browner, with bubble type and flowing stripes.
- Modernism is stricter and cooler.
- Memphis is louder, with squiggles and black-and-white patterns.
