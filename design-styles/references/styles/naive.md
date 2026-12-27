# Naive

Also asked for as: naive art, childlike drawing, faux-naif, wobbly illustration.

Drawing without showing off. Proportions are wrong, lines wobble, and the honesty is the charm.

## Signature
1. Crayon, marker or brush marks with visible pressure.
2. Flat figures without correct perspective or scale.
3. Bright, unmixed colours on lots of white or raw paper.
4. Small neat type that contrasts with messy drawing.

## Use it for
Good for: indie cafes, record sleeves, festivals, ceramics, children's books, natural wine, personal sites.
Avoid for: engineering, banking, luxury polish.

## Colours
| Role | Hex | Share |
|---|---|---|
| Paper | `#FBFAF5` | 60% |
| Marker blue | `#1F4FD8` | 10% |
| Red | `#E5392E` | 10% |
| Pink | `#F9A8C9` | 8% |
| Yellow | `#F9D62B` | 7% |
| Black | `#141414` | 5% |

## Typography
- Display: your own wobbly SVG letters, or Gaegu, Caveat Brush or Rock Salt; or one plain bold sans word; fallback `"Comic Sans MS", cursive`.
- Body: Inter or Helvetica 500, small (14 to 16px), tight, straight.
- That contrast shows the crudeness is a choice.

## Layout
Drawings wander over the whole page and into the margins, at unrelated sizes. Text sits in one tidy centred or left block, and drawings respect it only a little.

## Shapes and effects
Uneven strokes with round ends, open outlines, colour that misses the line, crossed-out mistakes, handwritten notes with arrows. Slight displacement filter for crayon texture. No gradients or shadows.

## Imagery
Faces with both eyes on one side, dogs, suns, houses, cups, flowers, snakes. Draw quickly: few points, no symmetry, lines that overshoot.

## CSS
```css
:root {
  --bg: #FBFAF5; --surface: #FFFFFF; --text: #141414;
  --primary: #1F4FD8; --on-primary: #FFFFFF; --secondary: #E5392E; --accent: #F9D62B;
  --font-display: "Gaegu", "Comic Sans MS", cursive;
  --font-body: "Inter", "Helvetica Neue", Arial, sans-serif;
  --radius: 38px 52px 34px 60px / 48px 36px 58px 40px; --border: 4px solid #141414; --shadow: none;
}
.crayon { filter: url(#crayon); }
/* <filter id="crayon"><feTurbulence type="fractalNoise" baseFrequency=".09" numOctaves="2"/><feDisplacementMap in="SourceGraphic" scale="6"/></filter>
   Strokes: fill="none" stroke-width="7 to 14" stroke-linecap="round" stroke-linejoin="round"; keep fill shapes offset 6 to 10px from the outline */
```

## Do and don't
- Do keep mistakes.
- Do vary the tools: thick marker, thin pen, crayon fill.
- Don't use smooth, equal-width icon lines.
- Don't use a tidy grid of drawings.

## Accessibility
Text block stays plain and high contrast. Hide decorative scribbles from screen readers. White on blue passes; yellow is for fills.

## Tell it apart
- Type Doodles are skilled lettering.
- Kidcore is shiny products and mascots.
- Vector Minimalism is smooth and exact.
