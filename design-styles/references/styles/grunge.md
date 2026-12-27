# Grunge

Also asked for as: 90s grunge, distressed, Ray Gun style, alternative rock poster.

The worn, moody look of 1990s underground music. The page seems photocopied, scratched, wet and taped back together.

## Signature
1. Damaged surface over everything: grain, stains, scratches, photocopy noise.
2. Distressed or typewriter type, partly missing, overlapping, uneven.
3. Dirty muted palette with one dried-blood red.
4. Torn edges and layered scraps around a dark photo.

## Use it for
Good for: bands, skate, horror, zines, denim, indie films, poetry.
Avoid for: medical, food, finance, children's products.

## Colours
| Role | Hex | Share |
|---|---|---|
| Stained paper | `#CFC4AB` | 45% |
| Soot | `#1C1A17` | 35% |
| Dried red | `#8E2A22` | 12% |
| Mould green | `#5E6148` | 8% |

## Typography
- Display: Rubik Dirt, Rubik Distressed or Special Elite; fallback `"Courier New", "American Typewriter", monospace`. Mix sizes within a line and let baselines slip.
- Body: Special Elite or Courier Prime, 16px, line height 1.5.
- Handwritten scrawl (Rock Salt) for one short note only.

## Layout
Layer first, align later. Off-centre focus, text running under pictures, notes in margins, blocks at slightly wrong angles (1 to 4 degrees). Keep a dark mass on one side for weight.

## Shapes and effects
SVG `feTurbulence` for grain and eroded edges, `clip-path` for torn paper, tape strips, ink blots, scratched lines, stamp rings. Blend with `multiply`. Nothing shiny.

## Imagery
Grainy black-and-white landscapes, eyes, wires, weeds, empty streets, blurred faces. Without photos, build silhouettes and roughen them with a displacement filter.

## CSS
```css
:root {
  --bg: #CFC4AB; --surface: #E2D9C3; --text: #1C1A17;
  --primary: #8E2A22; --on-primary: #F1E9D6; --secondary: #5E6148; --accent: #8E2A22;
  --font-display: "Rubik Dirt", "Special Elite", "Courier New", monospace;
  --font-body: "Special Elite", "Courier New", monospace;
  --radius: 0; --border: 2px solid #1C1A17; --shadow: none;
}
.rough { filter: url(#rough); }
.torn { clip-path: polygon(0 3%, 9% 0, 21% 4%, 38% 1%, 55% 4%, 73% 0, 100% 3%, 98% 97%, 80% 100%, 61% 96%, 40% 99%, 18% 96%, 2% 100%); }
/* <filter id="rough"><feTurbulence type="fractalNoise" baseFrequency=".04" numOctaves="3"/><feDisplacementMap in="SourceGraphic" scale="9"/></filter> */
```

## Do and don't
- Do damage layers separately so the wear looks real.
- Do leave one readable path through the mess.
- Don't use bright clean colours.
- Don't use ransom-note cut letters and slogans; that is Punk.

## Accessibility
Put facts on a cleaner patch of paper. Red on stained paper only at large sizes. Never apply the displacement filter to body text.

## Tell it apart
- Punk shouts, with sharp contrast; Grunge broods, with murk.
- Brutalism is bare but undamaged.
- Glitch damage is digital; Grunge damage is physical.
