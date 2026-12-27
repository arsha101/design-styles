# Glitch

Also asked for as: datamosh, RGB split, corrupted file, broken screen.

The beauty of a digital mistake: a picture or word caught while the signal fails.

## Signature
1. Red and cyan (or RGB) copies shifted sideways.
2. Horizontal slices of the picture displaced.
3. Pixel blocks, scan lines, noise and stretched pixels.
4. A calm original underneath, so the break is visible.

## Use it for
Good for: tech events, games, horror, electronic music, error pages, film titles.
Avoid for: banking, health, users who may believe the site is really broken.

## Colours
| Role | Hex | Share |
|---|---|---|
| Black | `#08080A` | 60% |
| White | `#F2F2F2` | 20% |
| Cyan | `#00F0FF` | 8% |
| Magenta red | `#FF0050` | 8% |
| Blue | `#2A3BFF` | 4% |

## Typography
- Display: Rubik Glitch, or better a plain bold sans (Inter 800, Chakra Petch 700) glitched in CSS; fallback `"Arial Black", Arial, sans-serif`.
- Body: JetBrains Mono or VT323, 15 to 18px, untouched.

## Layout
Start from an orderly centred or grid layout. Damage 10 to 30% of it: one band across the title, one corner of the picture. Scattered letters are possible if order remains guessable.

## Shapes and effects
`clip-path: inset()` slices with offset, `mix-blend-mode: screen` copies, `feColorMatrix` channel split, thin noise bars, blocks on a constant pixel grid. Movement in short bursts with long pauses.

## Imagery
Statues, faces, cities, hands, with slices moved or columns of pixels pulled into lines. In SVG, reuse the drawing with several clip rectangles.

## CSS
```css
:root {
  --bg: #08080A; --surface: #17171C; --text: #F2F2F2;
  --primary: #00F0FF; --on-primary: #08080A; --secondary: #FF0050; --accent: #2A3BFF;
  --font-display: "Chakra Petch", "Arial Black", Arial, sans-serif;
  --font-body: "JetBrains Mono", Consolas, monospace;
  --radius: 0; --border: 1px solid #F2F2F2; --shadow: none;
}
.glitch { position: relative; text-shadow: -5px 0 var(--secondary), 5px 0 var(--primary); }
.glitch::before, .glitch::after { content: attr(data-t); position: absolute; inset: 0; background: var(--bg); }
.glitch::before { clip-path: inset(22% 0 62% 0); transform: translateX(-22px); text-shadow: 6px 0 var(--primary); }
.glitch::after { clip-path: inset(58% 0 24% 0); transform: translateX(28px); text-shadow: -6px 0 var(--secondary); }
.noise { background: repeating-linear-gradient(0deg, rgba(255,255,255,.08) 0 1px, transparent 1px 3px); }
```

## Do and don't
- Do keep the damage horizontal, like a scan.
- Do leave buttons and facts intact.
- Don't glitch everything.
- Don't imitate a real virus or system alert.

## Accessibility
Animation must be short, optional and never flash more than three times a second. Duplicate layers from `content` can be read aloud, so hide them where possible. White on black passes.

## Tell it apart
- Deconstructivism is cut by a designer; Glitch is caused by a machine.
- Cyberpunk uses glitch as seasoning in a neon city.
- Vaporwave has slow, pastel errors.
