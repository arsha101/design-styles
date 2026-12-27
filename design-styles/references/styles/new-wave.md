# New Wave

Also asked for as: Swiss Punk, Weingart style, April Greiman style, 80s Californian new wave.

Typographic experiments that began in Basel in the 1970s and spread in the 1980s. Trained designers took the Swiss grid and played with it joyfully.

## Signature
1. Stair-stepped blocks and diagonal type on a grid that is still felt.
2. Large halftone dots and layered film textures.
3. Wide-spaced letters, reversed bars and changes of weight within a word.
4. Bright yellow, pink and turquoise with black.

## Use it for
Good for: culture, music, design conferences, magazines, art schools, summer events.
Avoid for: conservative finance, minimalist luxury.

## Colours
| Role | Hex | Share |
|---|---|---|
| Pale yellow | `#F8EFA8` | 35% |
| Black | `#151515` | 20% |
| Coral red | `#E8432F` | 18% |
| Turquoise | `#25A6A0` | 15% |
| Pink | `#F4A6BE` | 12% |

## Typography
- Display and body: Archivo or Inter in many weights; fallback `"Helvetica Neue", Arial, sans-serif`.
- Mix 300 and 900 in one word, spread letters 0.3em, reverse single words white on black bars.
- Body 15 to 16px in short blocks placed on steps.

## Layout
Begin with a Swiss grid. Offset blocks one module at a time to form stairs, run one line at 30 to 45 degrees, float pictures freely. Layers overlap but edges still agree with something.

## Shapes and effects
Stairs, triangles, grids of dots with changing size, torn film edges, thin rules of different lengths, small geometric confetti placed in rows. Flat colour plus halftone.

## Imagery
Collage of cut-out photos, landscapes, masks, fish, hands, with a halftone screen or one-colour print. Playful, sunny, slightly surreal.

## CSS
```css
:root {
  --bg: #F8EFA8; --surface: #FFFFFF; --text: #151515;
  --primary: #151515; --on-primary: #FFFFFF; --secondary: #E8432F; --accent: #25A6A0;
  --font-display: "Archivo", "Helvetica Neue", Arial, sans-serif;
  --font-body: "Archivo", "Helvetica Neue", Arial, sans-serif;
  --radius: 0; --border: 0 solid #151515; --shadow: none;
}
.stairs { clip-path: polygon(0 0, 100% 0, 100% 25%, 75% 25%, 75% 50%, 50% 50%, 50% 75%, 25% 75%, 25% 100%, 0 100%); background: var(--secondary); }
.dots { background: radial-gradient(circle, var(--text) 38%, transparent 40%) 0 0/16px 16px; -webkit-mask: linear-gradient(120deg, #000, transparent 75%); mask: linear-gradient(120deg, #000, transparent 75%); }
.bar { display: inline-block; background: var(--primary); color: var(--on-primary); padding: 4px 14px; letter-spacing: .3em; }
```

## Do and don't
- Do keep one neutral sans family and play with weight and space.
- Do make steps on a constant module.
- Don't mix many typefaces with historical ornament; that is Post-Modernism.
- Don't dirty it up; that is Grunge.

## Accessibility
Black on pale yellow, pink and turquoise passes. Wide letterspacing suits short words only. Keep text off mid-size dots.

## Tell it apart
- Swiss obeys the grid; New Wave teases it.
- Punk is angry and hand-made; New Wave is skilled and sunny.
- Memphis is objects and patterns, less typographic.
