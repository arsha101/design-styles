# Memphis

Also asked for as: Memphis Milano, 80s geometric pattern, squiggle pattern, Saved by the Bell style.

The playful language of a Milan design group of the 1980s, started as a protest against good taste.

## Signature
1. Squiggles, zigzags, triangles, dots and confetti lines.
2. Black-and-white patterns against bright pastel and primary colours.
3. Shapes stacked like odd furniture or toys.
4. Chaos that is still balanced, with gaps between pieces.

## Use it for
Good for: events, ice cream, kids and teens, social posts, packaging, presentations with humour.
Avoid for: luxury, law, grief, long reading.

## Colours
| Role | Hex | Share |
|---|---|---|
| Pale pink ground | `#FFD9DE` | 45% |
| Teal | `#1BB3A9` | 15% |
| Yellow | `#FFCF33` | 15% |
| Coral | `#FF5A4E` | 12% |
| Violet | `#6A4BC4` | 5% |
| Black | `#141414` | 8% |

## Typography
- Display: Righteous, Bungee or Rammetto One; fallback `"Arial Black", "Futura", sans-serif`. Letters may sit in different shapes or colours.
- Body: Poppins or Outfit 500, 16 to 17px.

## Layout
Scatter with a plan: large shapes in two opposite corners, small ones thinning out toward the text. Tilt pieces 10 to 40 degrees. Text sits on a clean block in the middle.

## Shapes and effects
Wavy lines with round ends, half circles, cylinders, stairs, grids, terrazzo specks. Hard offset shadow in black or pattern. Mix outline, solid and patterned versions of one shape. No gradient.

## Imagery
Lamps, vases, chairs, plants, cassettes, fruit built from blocks and patterned surfaces.

## CSS
```css
:root {
  --bg: #FFD9DE; --surface: #FFFFFF; --text: #141414;
  --primary: #FFCF33; --on-primary: #141414; --secondary: #1BB3A9; --accent: #FF5A4E;
  --font-display: "Righteous", "Arial Black", Futura, sans-serif;
  --font-body: "Poppins", "Century Gothic", Arial, sans-serif;
  --radius: 0; --border: 4px solid #141414; --shadow: 10px 10px 0 #141414;
}
.p-dash { background: radial-gradient(ellipse 60% 18%, var(--text) 60%, transparent 64%) 0 0/26px 22px, #FFF; }
.p-zig { background: linear-gradient(135deg, var(--text) 25%, transparent 25%) -12px 0/24px 24px, linear-gradient(225deg, var(--text) 25%, transparent 25%) -12px 0/24px 24px, linear-gradient(315deg, var(--text) 25%, transparent 25%) 0 0/24px 24px, linear-gradient(45deg, var(--text) 25%, #FFF 25%) 0 0/24px 24px; }
/* Squiggle: <path d="M0 20 q15 -30 30 0 t30 0 t30 0 t30 0" fill="none" stroke="#FF5A4E" stroke-width="10" stroke-linecap="round"/> */
```

## Do and don't
- Do include at least one black-and-white pattern.
- Do vary size strongly: one giant, a few medium, many tiny.
- Don't fill every space; that is Maximalism.
- Don't use only red, blue and yellow on cream; that is Bauhaus.

## Accessibility
Black on pink, yellow and teal passes. Keep patterns out of the text area and mark decoration as hidden for screen readers.

## Tell it apart
- Bauhaus shapes are orderly and functional; Memphis shapes are silly on purpose.
- New Wave is typographic and photographic.
- Kidcore has recognisable toys and cartoon faces.
