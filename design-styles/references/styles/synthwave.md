# Synthwave

Also asked for as: outrun, retrowave, 80s neon sunset.

A cinematic memory of 1980s sci-fi, arcades and night drives. It is sincere, fast and glowing.

## Signature
1. A neon perspective grid running to a horizon.
2. A huge striped sunset going from yellow to magenta.
3. Dark indigo sky with stars.
4. Chrome or neon-outlined slanted title.

## Use it for
Good for: games, electronic music, tech events, car culture, streaming overlays, film titles.
Avoid for: nature, wellness, formal documents.

## Colours
| Role | Hex | Share |
|---|---|---|
| Night | `#120826` | 55% |
| Hot pink | `#FF2E97` | 18% |
| Violet | `#7B2FF7` | 12% |
| Cyan | `#2DE2E6` | 10% |
| Sun yellow | `#FFD319` | 5% |

## Typography
- Display: Monoton for neon tubing, Audiowide or Orbitron 800 for chrome (neither has a true italic, so slant it with `transform: skewX(-10deg)`); fallback `"Arial Black", Impact, sans-serif`.
- One brush script word (Yellowtail) may cross the chrome title.
- Body: Rajdhani or Exo 2, 500, 18px, on solid dark.

## Layout
One-point perspective. Horizon at 55 to 65% height, sun centred on it, title over the sun, grid below, details at the bottom on a solid dark strip so the grid does not run through the words. Symmetry makes speed.

## Shapes and effects
CSS 3D grid, glow with layered `text-shadow`, chrome gradients (sky blue, white, dark line, magenta), star glints, faint scan lines. Triangles and thin laser lines as accents.

## Imagery
Wedge-shaped cars, palms and mountains in silhouette, city skylines, laser discs, joysticks.

## CSS
```css
:root {
  --bg: #120826; --surface: #1F0F3D; --text: #F7EFFF;
  --primary: #FF2E97; --on-primary: #120826; --secondary: #7B2FF7; --accent: #2DE2E6;
  --font-display: "Audiowide", "Arial Black", Impact, sans-serif;
  --font-body: "Rajdhani", "Trebuchet MS", Arial, sans-serif;
  --radius: 4px; --border: 2px solid #2DE2E6; --shadow: 0 0 18px #FF2E97;
}
.floor { height: 40vh; background: linear-gradient(var(--primary) 2px, transparent 2px) 0 0/80px 60px, linear-gradient(90deg, var(--primary) 2px, transparent 2px) 50% 0/80px 60px; transform: perspective(300px) rotateX(62deg); transform-origin: top; }
.sun { aspect-ratio: 1; border-radius: 50%; background: linear-gradient(#FFD319, #FF2E97 75%); -webkit-mask: linear-gradient(#000 50%, transparent 50% 53%, #000 53% 62%, transparent 62% 66%, #000 66% 75%, transparent 75% 81%, #000 81%); mask: linear-gradient(#000 50%, transparent 50% 53%, #000 53% 62%, transparent 62% 66%, #000 66% 75%, transparent 75% 81%, #000 81%); }
.chrome { background: linear-gradient(#2DE2E6, #FFFFFF 48%, #3A1470 50%, #FF2E97 80%, #FFD319); -webkit-background-clip: text; background-clip: text; color: transparent; }
```

## Do and don't
- Do keep the sky dark so the neon has something to light.
- Do reserve cyan for interactive or key items.
- Don't use pastel skies, statues or old desktop windows; that is Vaporwave.
- Don't make every element glow.

## Accessibility
Pale text on night passes. Pure pink text is for large sizes. Slow or stop moving grids under `prefers-reduced-motion`.

## Tell it apart
- Vaporwave is pastel, ironic and still.
- Cyberpunk is a dirty rainy city, not a clean horizon.
- Italo Disco is glamorous and human, with airbrushed colour.
