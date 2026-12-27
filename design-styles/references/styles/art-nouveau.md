# Art Nouveau

Also asked for as: Mucha style, Jugendstil, Belle Epoque poster, whiplash style.

A decorative style from about 1890 to 1910 that took its line from plants, hair and water.

## Signature
1. Long whiplash curves that start and end thin.
2. A figure or flower inside a circular halo or arch.
3. An ornamental border that grows out of the picture, with panels for text.
4. Hand-shaped lettering that swells and fits its panel.

## Use it for
Good for: perfume, tea, wine, botanicals, books, theatre, tarot, wedding stationery.
Avoid for: software dashboards, sport, discount retail.

## Colours
| Role | Hex | Share |
|---|---|---|
| Parchment | `#F2E6CC` | 45% |
| Deep olive line | `#3B3A22` | 20% |
| Sage | `#8A9A6B` | 15% |
| Dusty rose | `#C4816F` | 12% |
| Old gold | `#B98A3A` | 8% |

Muted, slightly yellowed colours, as if printed by lithography.

## Typography
- Display: Federo, Elsie Swash Caps or Metamorphous; fallback `"Arnold Boecklin", "Papyrus", Georgia, serif`. Mixed case or capitals, tracking 0.02em.
- Body: Cormorant Garamond 500 or Gilda Display, 19px, line height 1.5.
- Curve the title along an arch with SVG `textPath` whenever possible.

## Layout
Tall and narrow. Title in an arched panel at the top, picture in the middle, details in a lower cartouche. Border and picture touch or overlap. Symmetrical frame, asymmetrical contents.

## Shapes and effects
Outline shapes with a thick outer contour and thin inner lines. Vines, lilies, poppies, irises, dragonflies, peacock feathers, flowing hair. Flat colour areas with gentle tonal shifts. No straight-edged icons.

## Imagery
Illustration, not photography. Draw plants as SVG paths with S-curves and repeat them mirrored in the corners.

## CSS
```css
:root {
  --bg: #F2E6CC; --surface: #FAF2DF; --text: #3B3A22;
  --primary: #5C6B3C; --on-primary: #FAF2DF; --secondary: #C4816F; --accent: #B98A3A;
  --font-display: "Federo", "Arnold Boecklin", Papyrus, Georgia, serif;
  --font-body: "Cormorant Garamond", Georgia, serif;
  --radius: 120px 120px 12px 12px; --border: 4px solid #3B3A22; --shadow: none;
}
.panel { background: var(--surface); border: var(--border); border-radius: var(--radius); outline: 2px solid var(--accent); outline-offset: -12px; }
.halo { border-radius: 50%; border: 10px double var(--accent); background: radial-gradient(circle, #FAF2DF 55%, #C9D0A8 56% 62%, #E3C9A6 63%); }
/* Vine: <path d="M10 190 C10 90 120 130 100 40 S200 10 180 90" fill="none" stroke="var(--text)" stroke-width="5" stroke-linecap="round"/> */
```

## Do and don't
- Do let ornament grow from one corner to the next like a plant.
- Do vary line thickness.
- Don't use chevrons, sunbursts or hard steps; that is Art Deco.
- Don't use pure black or neon colours.

## Accessibility
Olive on parchment passes. Rose and gold are for decoration, not small text. Curved or decorated words need plain text nearby or a proper label.

## Tell it apart
- Art Deco is geometric and metallic.
- Psychedelic borrowed the curves but uses vibrating, saturated colours.
- Gothic is dark, pointed and medieval.
