# Experimental Type

Also asked for as: expressive typography, kinetic type poster, type as image.

An approach, not a period: letters stop being a neutral carrier and become the picture. Legibility is traded, on purpose, for feeling.

## Signature
1. Letters are the only or main image, filling at least 70% of the surface.
2. One clear distortion idea: stretch, slice, melt, repeat, crop or orbit.
3. Extreme scale contrast between giant letters and tiny text.
4. Few colours, so form does the talking.

## Use it for
Good for: music, festivals, theatre, type foundries, dance, fashion, magazine covers.
Avoid for: instructions, forms, safety information, long text.

## Colours
| Role | Hex | Share |
|---|---|---|
| White | `#F7F5F0` | 40% |
| Black | `#0A0A0A` | 45% |
| Red | `#DF1F26` | 15% |

Any one saturated colour can replace the red.

## Typography
- Display: Anton, Archivo (width axis 62 to 125) or Rubik Mono One; fallback `Impact, "Arial Black", sans-serif`.
- Body: Archivo 500, 14 to 16px, tight blocks that lock into gaps between giant letters.
- Let the meaning choose the distortion: "jump" rises, "echo" repeats, "slow" stretches.

## Layout
Start with one word. Scale it until it breaks the frame, then split it over lines without hyphens. Pack small text into the counters and gaps. Rotate some lines 90 degrees. Keep one straight, readable line with the facts.

## Shapes and effects
SVG transforms, `clip-path` slices, repeated outlines, letters on a path, rays or wedges that extend letter strokes. No decoration that is not made from type.

## Imagery
Optional: one cut-out figure that interacts with the letters, standing on them or hidden behind them.

## CSS
```css
:root {
  --bg: #F7F5F0; --surface: #FFFFFF; --text: #0A0A0A;
  --primary: #DF1F26; --on-primary: #FFFFFF; --secondary: #0A0A0A; --accent: #DF1F26;
  --font-display: "Anton", Impact, "Arial Black", sans-serif;
  --font-body: "Archivo", Arial, sans-serif;
  --radius: 0; --border: 0 solid #0A0A0A; --shadow: none;
}
.giant { font: 400 60vw/.72 var(--font-display); text-transform: uppercase; margin-left: -4vw; }
.tall { display: inline-block; transform: scaleY(2.1); transform-origin: top; }
.slice { position: relative; } .slice::after { content: attr(data-t); position: absolute; inset: 0; clip-path: inset(48% 0 30% 0); transform: translateX(.12em); color: var(--primary); }
```

## Do and don't
- Do choose one distortion and push it far.
- Do repeat the key facts in plain type.
- Don't use a different novelty font for each word.
- Don't distort by accident: a 10% stretch only looks like an error.

## Accessibility
Put the real word in the HTML and mark distorted copies `aria-hidden="true"`. Animated type must respect `prefers-reduced-motion`.

## Tell it apart
- Deconstructivism breaks the whole layout; here the layout may be simple while letters perform.
- Type Doodles are drawn by hand and cheerful.
- Swiss keeps letters intact.
