# Type Doodles

Also asked for as: hand lettering, doodle letters, drawn type, sketchbook lettering.

Words drawn, not typed. Letters get shadows, faces, stars and wobble, as in a talented friend's notebook.

## Signature
1. Hand-drawn letters with uneven weight and bounce.
2. Block shadows, inline strokes, stripes or cracks inside letters.
3. Each word shaped by its meaning (arched, leaning, exploding).
4. Small doodles around the words: stars, rays, arrows, drips.

## Use it for
Good for: posters, cafes, stickers, T-shirts, book covers, school events, social posts.
Avoid for: legal text, formal invitations, interfaces with many labels.

## Colours
| Role | Hex | Share |
|---|---|---|
| Ink | `#15130F` | 35% |
| Paper | `#FFF9EC` | 25% |
| Red | `#EE4036` | 15% |
| Sky | `#39B7CD` | 13% |
| Mustard | `#EFB23A` | 12% |

## Typography
- Display: draw letters as SVG paths when possible. Otherwise start from Rubik Doodle Shadow, Londrina Solid, Londrina Shadow, Chewy or Cabin Sketch and add shadow, rotation and marks; fallback `"Comic Sans MS", "Chalkboard SE", cursive`.
- Body: Patrick Hand or Gochi Hand, 19 to 20px.
- Two letter treatments per piece, repeated.

## Layout
Fit words together like a puzzle: panels of different sizes, each with one word, or one tight lettering block. Lines curve, rise and fall. Small words sit in ribbons.

## Shapes and effects
Offset block shadow with diagonal lines, inline highlights, speckled ink, rays, sparkles, underlines. Rough edge from a gentle displacement filter. Flat colours only.

## Imagery
Only what a pen would add: faces in letters, clouds, cups, lightning. The word stays the hero.

## CSS
```css
:root {
  --bg: #FFF9EC; --surface: #FFFFFF; --text: #15130F;
  --primary: #15130F; --on-primary: #FFF9EC; --secondary: #39B7CD; --accent: #EE4036;
  --font-display: "Londrina Solid", "Comic Sans MS", "Chalkboard SE", cursive;
  --font-body: "Patrick Hand", "Comic Sans MS", cursive;
  --radius: 14px 22px 12px 26px; --border: 5px solid #15130F; --shadow: none;
}
.block { color: var(--bg); -webkit-text-stroke: 5px var(--text); paint-order: stroke fill; text-shadow: 2px 2px 0 var(--text), 4px 4px 0 var(--text), 6px 6px 0 var(--text), 8px 8px 0 var(--text), 10px 10px 0 var(--text); }
.bounce span { display: inline-block; } .bounce span:nth-child(odd) { transform: rotate(-5deg) translateY(-6px); } .bounce span:nth-child(even) { transform: rotate(4deg) translateY(5px); }
```

## Do and don't
- Do rotate and move letters individually.
- Do draw doodles that relate to the word.
- Don't leave a handwriting font untouched on a straight line.
- Don't use perfect geometric shapes beside wobbly letters.

## Accessibility
Split letters need an `aria-label` on the whole word. Ink on paper and paper on ink pass. Keep handwriting body text at 19px or more.

## Tell it apart
- Pop Art has dots, panels and objects.
- Naive drawing is unskilled on purpose; Type Doodles are skilful lettering.
- Psychedelic letters melt to fill a shape and are hard to read.
