# Cyberpop

Also asked for as: holographic pastel, cute cyber, pastel tech collage.

The friendly cousin of cyberpunk. Technology is a toy box: holograms, stickers and old computer windows in candy neon.

## Signature
1. Holographic foil in pink, aqua, lilac and lemon.
2. Scattered sticker collage on a white or periwinkle grid.
3. Old desktop windows, cursors and dialog boxes.
4. Playful floating objects: dolphins, astronauts, game consoles, planets.

## Use it for
Good for: apps for young adults, music, streaming, stationery, stickers, tech events with humour.
Avoid for: heritage, law, serious security products.

## Colours
| Role | Hex | Share |
|---|---|---|
| Lab white | `#F4F3FB` | 40% |
| Periwinkle | `#5B55E8` | 20% |
| Neon pink | `#FF6FD8` | 15% |
| Aqua | `#5CF0E4` | 15% |
| Lemon | `#F6FF7A` | 10% |

## Typography
- Display: Unbounded or Dela Gothic One; fallback `"Arial Rounded MT Bold", Verdana, sans-serif`. Bend one short word along a wave.
- Interface pieces: Pixelify Sans or Silkscreen.
- Body: Space Grotesk 500, 16px.
- Japanese or other scripts only when the meaning is right for the subject.

## Layout
Thin grid background, stickers of very different sizes thrown around it, one window as the text container. Tilt stickers up to 15 degrees; keep windows straight.

## Shapes and effects
Holographic conic gradients, white sticker borders, checkerboard patches, wavy line patches, small stars. Light glow only around neon items. Crisp, cheerful, little noise.

## Imagery
Objects re-coloured in one holographic gradient so they feel like a set. Draw them as simple silhouettes with foil fill and a white outline.

## CSS
```css
:root {
  --bg: #F4F3FB; --surface: #FFFFFF; --text: #1D1752;
  --primary: #4B45D6; --on-primary: #FFFFFF; --secondary: #FF6FD8; --accent: #5CF0E4;
  --font-display: "Unbounded", "Arial Rounded MT Bold", Verdana, sans-serif;
  --font-body: "Space Grotesk", Verdana, sans-serif;
  --radius: 14px; --border: 2px solid #1D1752; --shadow: 0 8px 20px rgba(75,69,214,.25);
}
body { background: var(--bg) linear-gradient(#D9D6F5 1px, transparent 1px) 0 0/32px 32px; background-image: linear-gradient(#D9D6F5 1px, transparent 1px), linear-gradient(90deg, #D9D6F5 1px, transparent 1px); }
.holo { background: conic-gradient(from 40deg, #FF9BE5, #F6FF9A, #7DF5EA, #A9A2FF, #FF9BE5); }
.sticker { filter: drop-shadow(0 0 0 #FFF) drop-shadow(3px 0 0 #FFF) drop-shadow(-3px 0 0 #FFF) drop-shadow(0 3px 0 #FFF) drop-shadow(0 -3px 0 #FFF) drop-shadow(0 6px 8px rgba(29,23,82,.25)); }
.window > header { background: linear-gradient(90deg, var(--primary), var(--secondary)); height: 28px; }
```

## Do and don't
- Do keep it light and funny.
- Do unify unrelated stickers with the same foil.
- Don't use rain, grime and darkness; that is Cyberpunk.
- Don't use statues and sunset melancholy; that is Vaporwave.

## Accessibility
Indigo on lab white passes. Neon pink, aqua and lemon carry dark text only. Text sits in windows, never directly on foil.

## Tell it apart
- Vaporwave is slow, dreamy and ironic; Cyberpop is bouncy and new.
- Y2K shows one glossy gadget in icy blue; Cyberpop shows many pastel stickers.
- Future Funk is saturated, disco and anime-driven.
