# Vaporwave

Also asked for as: aesthetic, A E S T H E T I C, 90s mall dream, seapunk-adjacent.

An internet art style from the early 2010s that replays 1980s and 90s consumer culture as a slow pastel dream, half love and half joke.

## Signature
1. Pink, lilac and turquoise gradient sky.
2. Classical busts and columns next to old computer windows.
3. Checkerboard or grid floor, palm trees, calm water.
4. Full-width spaced letters and a slight sense of error.

## Use it for
Good for: music, art projects, playful merchandise, videos, sites with irony.
Avoid for: clear selling, healthcare, traditional businesses.

## Colours
| Role | Hex | Share |
|---|---|---|
| Lilac | `#C9B6F2` | 30% |
| Pink | `#FF9ECF` | 25% |
| Turquoise | `#5FD6D0` | 20% |
| Deep violet | `#3A1E6B` | 15% |
| Peach sun | `#FFC59E` | 10% |

## Typography
- Display: Times New Roman or Playfair Display italic, stretched or widely spaced (0.3em); fallback `"Times New Roman", serif`. Alternative: pixel system type (VT323).
- Body: VT323 at 20px or Tahoma/Arial at 15px inside windows.
- Japanese text must be correct and relevant (for example the real translation of the title).

## Layout
Still and staged. An empty scene with low horizon, one statue or column, one or two windows floating off-centre. Leave dreamy gaps. Objects do not share a believable scale.

## Shapes and effects
Bevelled grey windows, checkerboard in perspective, thin grid, slight pink and cyan offset, soft VHS noise. Gradients are slow and pastel. Few hard glows.

## Imagery
Marble busts, columns, palms, dolphins, fountains, early 3D shapes, tropical fish, cassette tapes. Draw a column and arch in SVG with two-tone shading.

## CSS
```css
:root {
  --bg: #C9B6F2; --surface: #D6D3DE; --text: #3A1E6B;
  --primary: #3A1E6B; --on-primary: #FFFFFF; --secondary: #FF9ECF; --accent: #5FD6D0;
  --font-display: "Playfair Display", "Times New Roman", serif;
  --font-body: "VT323", "Courier New", monospace;
  --radius: 0; --border: 2px outset #F2F0F7; --shadow: 6px 6px 0 rgba(58,30,107,.25);
}
.sky { background: linear-gradient(#A7A2F0, #FF9ECF 55%, #FFC59E 72%, #5FD6D0 72%); }
.checker { background: repeating-conic-gradient(#FFFFFF 0 25%, #5FD6D0 0 50%) 0 0/80px 80px; transform: perspective(280px) rotateX(60deg); transform-origin: top; }
.window { background: var(--surface); border: var(--border); box-shadow: var(--shadow); } .window > header { background: linear-gradient(90deg, #3A1E6B, #FF9ECF); color: #FFF; padding: 2px 8px; }
.wide { letter-spacing: .35em; text-transform: uppercase; }
```

## Do and don't
- Do include one absurd pairing, like a statue in a shopping window.
- Do slow everything down.
- Don't use a dark sky, fast car and hot neon; that is Synthwave.
- Don't imitate real brand logos.

## Accessibility
Deep violet on lilac, pink and turquoise passes. White on pastel fails. Spaced letters read letter by letter in some screen readers, so use CSS `letter-spacing`, not typed spaces.

## Tell it apart
- Synthwave is dark, fast and sincere.
- Future Funk is quick, dancing and saturated.
- Cyberpop is a cheerful sticker collage without melancholy.
