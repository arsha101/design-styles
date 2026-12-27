# Swiss

Also asked for as: International Typographic Style, Swiss Style, Helvetica poster.

A poster and print movement that matured in Switzerland in the 1950s. The designer steps back and lets a strict grid, one sans-serif family and a single strong picture deliver the message.

## Signature
1. A visible logic of columns: every text edge lines up with another edge.
2. One neutral grotesque, two or three sizes, with a big jump between them.
3. Asymmetric composition, text flush left with a ragged right edge, one large area left empty.
4. One flat colour field or one high-contrast photo doing all the emotional work.

## Use it for
Good for: events, museums, documentation, portfolios, timetables, finance and health information, anything where facts come first.
Avoid for: children's products, romance, nostalgia, brands that need warmth or mess.

## Colours
| Role | Hex | Share |
|---|---|---|
| Paper | `#F4F2EE` | 60% |
| Ink | `#111111` | 25% |
| Signal red | `#D9261C` | 15% |
| Alternative field | `#1F9E3A` or `#1D4ED8` | replaces red, never joins it |

One field colour per piece. Tints and gradients weaken it.

## Typography
- Display and body: Inter or Hanken Grotesk; fallback `"Helvetica Neue", Helvetica, Arial, sans-serif`.
- Display bold, tracking -0.04em, line height 0.9. Body regular at 16 to 18px, line height 1.4.
- Lowercase or sentence case for headlines. Emphasise with size or weight, not italics or underlines.
- Build the scale in big steps, for example 14 / 18 / 56 / 180.

## Layout
12 columns on web, 4 on posters. Put the headline on a column line that is not the left margin, group facts (date, place, price) in narrow columns, and hang every group from a shared horizontal line. Rotating the whole text block 90 or about 30 degrees is authentic; rotating one stray word is not.

## Shapes and effects
Flat circles, bars and cropped numerals at huge scale. Thin rules only when they separate information. No shadows, no rounded corners, no texture beyond a photographic halftone.

## Imagery
One cut-out or tightly cropped black-and-white photo, or a halftone overprinted in one ink. Without a photo, crop a giant numeral or letter as the image.

## CSS
```css
:root {
  --bg: #F4F2EE; --surface: #FFFFFF; --text: #111111;
  --primary: #D9261C; --on-primary: #FFFFFF; --secondary: #111111; --accent: #D9261C;
  --font-display: "Inter", "Helvetica Neue", Helvetica, Arial, sans-serif;
  --font-body: "Inter", "Helvetica Neue", Helvetica, Arial, sans-serif;
  --radius: 0; --border: 0 solid #111111; --shadow: none;
}
.grid { display: grid; grid-template-columns: repeat(12, 1fr); column-gap: 24px; }
.display { font: 700 clamp(56px, 14vw, 200px)/.88 var(--font-display); letter-spacing: -.045em; grid-column: 4 / -1; }
.facts { grid-column: span 3; border-top: 1px solid var(--text); padding-top: 8px; }
```

## Do and don't
- Do decide the grid first, then place content on it.
- Do let one third of the surface stay empty.
- Don't centre anything.
- Don't add a second typeface or a decorative icon.

## Accessibility
Ink on paper is very strong. White on the red field works for all sizes; keep black text off the red. Very tight tracking is for large type only.

## Tell it apart
- Modernism builds pictures from abstract shapes; Swiss is led by text on a grid.
- Minimalism removes until almost nothing is left; Swiss can be full of information, just ordered.
- Bauhaus uses three primaries and shapes as decoration; Swiss uses one colour.
