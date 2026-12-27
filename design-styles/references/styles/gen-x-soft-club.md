# Gen X Soft Club

Also asked for as: Y2K chill, 90s soft futurism, trip-hop album cover, blurry rave nostalgia.

The after-hours mood of the late 1990s and early 2000s: club culture remembered through haze, motion blur and a tired video tape.

## Signature
1. Everything photographic is soft: motion blur, glow, haze.
2. Blue-violet dusk with pastel neon spots in pink and aqua.
3. Thin, wide, understated sans, small against a large calm image.
4. Faint tech traces: circles, fine grid, time codes, VHS lines.

## Use it for
Good for: electronic music, night events, fashion lookbooks, podcasts, moody portfolios, games.
Avoid for: hard selling, children, urgent information.

## Colours
| Role | Hex | Share |
|---|---|---|
| Dusk violet | `#2B2A5E` | 45% |
| Haze blue | `#6F86D6` | 25% |
| Pastel aqua | `#8FE3E8` | 12% |
| Soft pink | `#F3A3CF` | 12% |
| Pale light | `#F1F2FF` | 6% |

A cooler alternative from the same period uses misty teal, silver and pale green. Keep it equally hazy.

## Typography
- Display: Michroma, Krona One or Tomorrow 300; fallback `"Eurostile", "Helvetica Neue", Arial, sans-serif`. Lowercase or sentence case, modest size (28 to 72px).
- Body: Inter or Helvetica 400, 14 to 16px. Small time codes in the same face.

## Layout
Full-bleed blurred image. Type sits low or to one side, aligned to a few thin lines, with much quiet space. Nothing shouts. Small details near the edges reward a closer look.

## Shapes and effects
Large blurred orbs (40 to 90px blur), light trails, concentric rings at 20% opacity, 1px grid, horizontal tape lines, soft grain (an SVG `feTurbulence` layer at 10 to 15% opacity). Transitions fade slowly.

## Imagery
Blurred dancers, car windows at night, headphones, stairwells, city lights, lens flare. Without photos, layer blurred ellipses and a softened silhouette: draw one simple dark profile or raised-arm figure in SVG, blur it more sideways than up and down (`feGaussianBlur stdDeviation="14 4"` for a figure about 500px tall, much less for a small one), and put a pale glow behind it.

## CSS
```css
:root {
  --bg: #2B2A5E; --surface: #3B3C7A; --text: #F1F2FF;
  --primary: #8FE3E8; --on-primary: #1C1B45; --secondary: #6F86D6; --accent: #F3A3CF;
  --font-display: "Michroma", "Eurostile", "Helvetica Neue", Arial, sans-serif;
  --font-body: "Inter", "Helvetica Neue", Arial, sans-serif;
  --radius: 18px; --border: 1px solid rgba(241,242,255,.4); --shadow: none;
}
.haze { background: radial-gradient(circle at 70% 25%, #8FE3E8 0, transparent 34%), radial-gradient(circle at 25% 60%, #F3A3CF 0, transparent 36%), radial-gradient(circle at 60% 85%, #6F86D6 0, transparent 45%), var(--bg); filter: blur(34px); transform: scale(1.15); }
.tape { background: repeating-linear-gradient(0deg, rgba(241,242,255,.06) 0 1px, transparent 1px 4px); }
.rings { border-radius: 50%; background: repeating-radial-gradient(circle, transparent 0 22px, rgba(241,242,255,.25) 22px 23px); }
```

## Do and don't
- Do keep pictures blurred and type sharp.
- Do let it feel late, warm and slightly lonely.
- Don't use bubble chrome, starbursts and hot pink; that is Y2K.
- Don't make neon hard-edged; that is Synthwave or Cyberpunk.

## Accessibility
Pale text on dusk violet passes; over light haze add a darker veil. Keep facts at 16px, sharp and away from tape lines.

## Tell it apart
- Y2K is glossy and extrovert; Soft Club is matt, blurred and introvert.
- Vaporwave is ironic with statues and windows.
- Cyberminimalism is clean and current, without tape or nostalgia.
