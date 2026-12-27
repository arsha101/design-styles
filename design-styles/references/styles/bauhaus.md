# Bauhaus

Also asked for as: Bauhaus poster, primary shapes style, geometric 1920s German design.

The look that grew from the Bauhaus school in Germany (1919 to 1933), which joined art, craft and industry. Circle, square and triangle are the vocabulary, and nothing is ornament for its own sake.

## Signature
1. Circle, square, triangle and quarter-circle as the actual illustration.
2. Red, blue and yellow with black, on warm off-white.
3. Heavy black bars that structure the page.
4. Geometric sans lettering, often all lowercase, sometimes set vertically.

## Use it for
Good for: design events, education, furniture and architecture, toys, bold brand systems, icon sets.
Avoid for: soft or luxurious moods, long reading, delicate photography.

## Colours
| Role | Hex | Share |
|---|---|---|
| Paper | `#F1E8D4` | 45% |
| Black | `#161616` | 15% |
| Red | `#D5281F` | 15% |
| Blue | `#1B4A9C` | 15% |
| Yellow | `#F2B51D` | 10% |

Modern Bauhaus-inspired pattern posters also add orange, pink or green. Keep the three primaries dominant so the style still reads.

## Typography
- Display: Jost or Outfit; fallback `Futura, "Century Gothic", sans-serif`. Weight 700 to 800, lowercase, tracking -0.02em.
- Body: Jost 400 to 500, 17px, line height 1.5.
- Set one word vertically along a bar for instant recognition.

## Layout
Divide the page into a few square modules. Fill some modules with shapes, leave some for text. Balance by weight, not symmetry: one very large shape against several small ones. A 45 degree tilt of the whole composition is allowed, but keep all angles to 0, 45 or 90.

## Shapes and effects
Flat fills, crisp edges, shapes overlapping with a third colour where they cross. Concentric rings, half circles, stripes of equal width. No gradients, no shadows, no outlines around filled shapes.

## Imagery
Build faces, buildings and objects from basic shapes. If a photo is needed, make it black and white, cut it out, and place it on a colour circle.

## CSS
```css
:root {
  --bg: #F1E8D4; --surface: #FFFFFF; --text: #161616;
  --primary: #D5281F; --on-primary: #FFFFFF; --secondary: #1B4A9C; --accent: #F2B51D;
  --font-display: "Jost", Futura, "Century Gothic", sans-serif;
  --font-body: "Jost", Futura, "Century Gothic", sans-serif;
  --radius: 0; --border: 6px solid #161616; --shadow: none;
}
.tiles { display: grid; grid-template-columns: repeat(4, 1fr); }
.tile { aspect-ratio: 1; }
.quarter { background: radial-gradient(circle at 0 100%, var(--secondary) 0 99%, transparent 100%); }
.half { background: linear-gradient(var(--accent) 50%, var(--primary) 50%); }
.vertical { writing-mode: vertical-rl; font: 700 48px/1 var(--font-display); }
```

## Do and don't
- Do make every shape carry structure or meaning.
- Do keep shapes on a shared module size so they tile.
- Don't scatter small shapes as confetti; that is Memphis.
- Don't outline everything or add drop shadows; that is Neubrutalism.

## Accessibility
Black on cream or yellow is safe. White on red or blue is safe. Never put red text on blue, or yellow text on cream. Pair colour coding with shape.

## Tell it apart
- Constructivism is diagonal, political and mostly red and black with photos; Bauhaus is calm, square and uses all three primaries.
- Swiss drops the shapes and keeps the grid.
- Memphis uses similar shapes but scatters them with squiggles and pastel.
