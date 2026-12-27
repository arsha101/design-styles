# Deconstructivism

Also asked for as: deconstructed typography, Cranbrook style, broken grid.

A branch of late 20th century design that takes a layout apart in public. Order exists underneath, but it is cut, shifted and rebuilt wrongly.

## Signature
1. Slices: words and pictures cut into strips and displaced.
2. A skewed or doubled grid, with stray guide lines still visible.
3. Fragments scattered with purpose, big gaps next to dense clusters.
4. Two or three stark colours.

## Use it for
Good for: architecture, art schools, contemporary music, theory books, avant-garde fashion.
Avoid for: checkout, instructions, public services.

## Colours
| Role | Hex | Share |
|---|---|---|
| White | `#F6F6F4` | 50% |
| Black | `#0D0D0D` | 30% |
| Vermilion | `#E2431E` | 20% |

## Typography
- Display: Archivo (wide) or Syne 800, cut horizontally; fallback `"Arial Black", Arial, sans-serif`. Letters of one word may sit on different lines.
- Body: Space Grotesk or Archivo 400, 14 to 16px, in narrow columns of unequal width.
- Letterspacing swings from crushed to very wide.

## Layout
Design a normal layout first. Then cut it along two or three lines, shift the pieces, tilt one section 6 to 12 degrees, remove one part completely. Because an order existed, the break feels controlled.

## Shapes and effects
`clip-path` strips with offsets, crop marks, thin construction lines, strike-throughs, partial frames, overlapping transparent blocks. Clean edges, no grime.

## Imagery
One figure or building sliced and re-assembled. In SVG, reuse the same drawing in several clipped strips with different offsets.

## CSS
```css
:root {
  --bg: #F6F6F4; --surface: #FFFFFF; --text: #0D0D0D;
  --primary: #0D0D0D; --on-primary: #FFFFFF; --secondary: #E2431E; --accent: #E2431E;
  --font-display: "Syne", "Arial Black", Arial, sans-serif;
  --font-body: "Space Grotesk", Arial, sans-serif;
  --radius: 0; --border: 1px solid #0D0D0D; --shadow: none;
}
.cut { position: relative; font: 800 180px/.8 var(--font-display); }
.cut > * { display: block; } .cut > :not(:first-child) { position: absolute; inset: 0; }
.cut > :nth-child(1) { clip-path: inset(0 0 62% 0); }
.cut > :nth-child(2) { clip-path: inset(38% 0 34% 0); transform: translateX(34px); }
.cut > :nth-child(3) { clip-path: inset(66% 0 0 0); transform: translateX(-18px); }
```

## Do and don't
- Do keep a hidden structure so fragments still relate.
- Do leave real empty space between ruptures.
- Don't add many colours or historical jokes.
- Don't add noise or RGB fringes; that is Glitch.

## Accessibility
The real text belongs in one element; sliced copies get `aria-hidden="true"`. Provide facts in an uncut block.

## Tell it apart
- Post-Modernism adds and quotes; Deconstructivism cuts and removes.
- Experimental Type changes letters, not necessarily the page.
- Glitch looks like a machine failed; this looks like a designer with a knife.
