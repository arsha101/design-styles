# Surveillance

Also asked for as: CCTV style, tracking UI, security camera aesthetic, face detection graphics.

The feeling of being watched. Pictures become evidence, marked by a machine.

## Signature
1. Detection boxes with labels around people and things.
2. Time stamps, camera numbers, REC marks and coordinates.
3. High viewpoint or grainy enlarged crops, often repeated.
4. Black, white or desaturated picture with one machine colour, green or red.

## Use it for
Good for: privacy topics, thrillers, streetwear, art shows, electronic music, security events.
Avoid for: hospitality, children, anything that needs warmth or could frighten the user.

## Colours
| Role | Hex | Share |
|---|---|---|
| Asphalt | `#2A2C2D` | 45% |
| Pale footage grey | `#C9CCCB` | 30% |
| Detection green | `#3BFF4F` | 12% |
| Alert red | `#FF2B2B` | 5% |
| Black | `#0A0B0B` | 8% |

Choose green or red as the leader.

## Typography
- Labels and body: Share Tech Mono, VT323 or IBM Plex Mono, 13 to 16px; fallback `"OCR A Std", Consolas, monospace`.
- Display: IBM Plex Mono 700 or Archivo Narrow 700 capitals; one word may be scrawled over the picture.

## Layout
Full-bleed footage as background with interface on top, or a wall of 4 to 9 camera tiles. The main text sits in a label box as if it were a detection result. Corner brackets mark the frame.

## Shapes and effects
Thin rectangles with filled label tabs, crosshairs, scan lines, pixelation, frame drops, zoomed insets joined by lines, blinking REC dot. Little glow.

## Imagery
Streets from above, corridors, crowds, cameras, backs of heads. Use drawn or anonymous figures with faces hidden, never a real person's identity. In SVG, simple figures from above with long shadows work well.

## CSS
```css
:root {
  --bg: #2A2C2D; --surface: #0A0B0B; --text: #E9ECEA;
  --primary: #3BFF4F; --on-primary: #0A0B0B; --secondary: #C9CCCB; --accent: #FF2B2B;
  --font-display: "IBM Plex Mono", Consolas, monospace;
  --font-body: "Share Tech Mono", Consolas, monospace;
  --radius: 0; --border: 2px solid #3BFF4F; --shadow: none;
}
.detect { position: absolute; border: var(--border); } .detect::before { content: attr(data-label); position: absolute; left: -2px; bottom: 100%; background: var(--primary); color: var(--on-primary); font: 400 14px var(--font-body); padding: 2px 6px; white-space: nowrap; }
.frame { background: linear-gradient(var(--text) 0 0) 0 0/40px 2px, linear-gradient(var(--text) 0 0) 0 0/2px 40px, linear-gradient(var(--text) 0 0) 100% 0/40px 2px, linear-gradient(var(--text) 0 0) 100% 0/2px 40px, linear-gradient(var(--text) 0 0) 0 100%/40px 2px, linear-gradient(var(--text) 0 0) 0 100%/2px 40px, linear-gradient(var(--text) 0 0) 100% 100%/40px 2px, linear-gradient(var(--text) 0 0) 100% 100%/2px 40px; background-repeat: no-repeat; }
.lines { background: repeating-linear-gradient(0deg, rgba(0,0,0,.28) 0 1px, transparent 1px 3px); }
```

## Do and don't
- Do give labels a double meaning that serves the message.
- Do make one box clearly the most important.
- Don't make a page that could pass for a real police or security notice.
- Don't add neon city glow; that is Cyberpunk.

## Accessibility
Green and pale grey on black pass. Put text in solid tabs rather than on footage. Blinking must be slow and stop under reduced motion.

## Tell it apart
- Tech Spec documents objects calmly.
- Glitch is about broken signals; here the system works too well.
- Cyberpunk shows the city; Surveillance shows the footage.
