# Cyberminimalism

Also asked for as: minimal futuristic, clean tech glow, soft sci-fi.

Minimalism that has seen the future: almost nothing on the page except precise type and one quiet signal of technology.

## Signature
1. Large plain field in pale grey or charcoal.
2. One soft glowing gradient, or one sparse drawing of thin lines and dots.
3. Thin, wide sans with small technical notes, some rotated 90 degrees.
4. One neon colour only.

## Use it for
Good for: AI and tech products, electronic music, galleries, conferences, hardware launches.
Avoid for: playful brands, crafts, information-heavy pages.

## Colours
| Role | Hex | Share |
|---|---|---|
| Mist grey | `#D4D5D7` | 70% |
| Graphite | `#16181A` | 12% |
| Neon coral | `#FF2D55` | 15% as glow |
| White | `#FFFFFF` | 3% |

Dark version: `#1B1C1E` ground, white lines, neon `#C6FF3D` or `#4DF0FF`.

## Typography
- Display: Tomorrow 300, Syncopate or Familjen Grotesk; fallback `"Eurostile", "Helvetica Neue", Arial, sans-serif`. Light, wide, capitals, 24 to 72px.
- Body: Inter 400 or IBM Plex Mono 13 to 16px.
- Use dashes, slashes and numbers as quiet decoration.

## Layout
Asymmetrical and calm. Text in one corner, glow in the opposite part, tiny line of text rotated on an edge. At least 60% untouched. A few fine markers hint at a coordinate system.

## Shapes and effects
Radial gradient with a very soft edge, hairlines, small plus signs, dots joined by 45 degree lines. Slow breathing animation of the glow. No glitch, texture noise or many panels.

## Imagery
Abstract light, orbits, circuits, or one simple object lit by the glow.

## CSS
```css
:root {
  --bg: #D4D5D7; --surface: #E3E4E6; --text: #16181A;
  --primary: #16181A; --on-primary: #FFFFFF; --secondary: #4B4F54; --accent: #FF2D55;
  --font-display: "Tomorrow", "Eurostile", "Helvetica Neue", Arial, sans-serif;
  --font-body: "Inter", "Helvetica Neue", Arial, sans-serif;
  --radius: 0; --border: 1px solid #16181A; --shadow: none;
}
.glow { background: radial-gradient(ellipse 75% 60% at 50% 100%, #FFC2CE 0, #FF2D55 38%, rgba(255,45,85,.55) 58%, transparent 78%); filter: blur(18px); }
.side { writing-mode: vertical-rl; font: 400 12px var(--font-body); letter-spacing: .04em; }
@media (prefers-reduced-motion: no-preference) { .glow { animation: breathe 9s ease-in-out infinite alternate; } }
@keyframes breathe { to { transform: scale(1.06); } }
```

## Do and don't
- Do choose glow or line drawing as the lead, not both.
- Do make the few words count.
- Don't add neon outlines, city or panels; that is Cyberpunk.
- Don't add gold or serifs; that is Luxury Minimal.

## Accessibility
Thin type needs size: 300 weight only above 24px. Graphite on mist passes. Text over the glow should be checked at its strongest colour.

## Tell it apart
- Minimalism has no technical hints.
- Tech Spec is full of data; here there is almost none.
- Glassmorphism puts cards over colour.
