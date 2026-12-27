# Chromecore

Also asked for as: liquid chrome, chrome type, metallic futurism, cyber chrome.

Everything is liquid metal. Shapes look poured, polished and lit in a dark studio.

## Signature
1. Mirror-like chrome with hard dark and light bands.
2. Liquid, bubbling or stretched star-like forms.
3. Dark background that lets reflections shine.
4. Small sharp star glints.

## Use it for
Good for: music, fashion, nightlife, 3D artists, tech launches, album covers, game logos.
Avoid for: warm local brands, long reading, eco products.

## Colours
| Role | Hex | Share |
|---|---|---|
| Black | `#08080C` | 50% |
| Chrome range | `#FFFFFF #C8D3E0 #6F7C90 #1B2130` | 35% |
| Ice blue | `#8FB8FF` | 8% |
| Violet | `#7A5CFF` | 7% |

## Typography
- Display: Syncopate, Michroma or Unbounded with chrome fill; fallback `"Eurostile", "Arial Black", sans-serif`.
- Body: Space Grotesk or Inter 400, 15 to 16px, pale grey. Plain body type makes the metal look better.

## Layout
One sculptural chrome object or word in the centre at large scale. Tiny technical text in the corners. Lots of darkness between them.

## Shapes and effects
Chrome comes from many stops: white, pale, dark, white, mid, dark. Curve the bands around the form. Add rim light in ice blue or violet, SVG `feSpecularLighting` for bevels, and 2 to 5 glints at the brightest points only.

## Imagery
Orbs, tubes, chains, stars, wireframe globes, drops. In SVG, stack three strokes of falling width (dark, mid, white) along the same path to make a metal tube.

## CSS
```css
:root {
  --bg: #08080C; --surface: #14161F; --text: #E3E9F2;
  --primary: #C8D3E0; --on-primary: #08080C; --secondary: #7A5CFF; --accent: #8FB8FF;
  --font-display: "Syncopate", "Eurostile", "Arial Black", sans-serif;
  --font-body: "Space Grotesk", Arial, sans-serif;
  --radius: 999px; --border: 1px solid #6F7C90; --shadow: 0 0 40px rgba(143,184,255,.25);
}
.chrome-text { background: linear-gradient(180deg, #FFF 0, #C8D3E0 28%, #39445A 49%, #F4F8FF 52%, #8C9AB0 74%, #1B2130 88%, #C8D3E0); -webkit-background-clip: text; background-clip: text; color: transparent; }
.orb { border-radius: 50%; background: radial-gradient(circle at 36% 24%, #FFF 0 5%, transparent 14%), radial-gradient(circle at 50% 118%, #8FB8FF 0 22%, transparent 40%), linear-gradient(180deg, #DCE5F0, #7F8CA1 40%, #10131C 52%, #59657A 70%, #E8EEF7); }
/* Tube: same path three times: stroke #1B2130 width 46, #8C9AB0 width 32, #FFF width 8 offset up */
```

## Do and don't
- Do use abrupt light-to-dark jumps; smooth grey gradients look like plastic.
- Do keep colour as a small reflection.
- Don't put chrome on body text or every button.
- Don't add sunsets and grids; that is Synthwave.

## Accessibility
Chrome words have areas of low contrast, so repeat the title in plain text or make it very large. Pale grey on black passes.

## Tell it apart
- Y2K is bright, plastic and playful.
- Synthwave uses chrome only for titles, inside a neon landscape.
- Cyberminimalism is quieter, with flat space and thin lines.
