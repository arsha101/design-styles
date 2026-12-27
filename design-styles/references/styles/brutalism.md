# Brutalism

Also asked for as: brutalist poster, raw web design, concrete style.

Named after the raw concrete buildings of the 1950s to 70s. In graphics it means showing the bare structure: oversized type, plain materials, no polish.

## Signature
1. Huge, heavy type jammed against edges or colliding with the picture.
2. Near-monochrome: concrete grey, black, white and one harsh red.
3. Rough black-and-white photos or halftones.
4. Exposed structure: raw labels, slashes, coordinates, default-looking lists and links.

## Use it for
Good for: architecture, art spaces, music, fashion, manifestos, bold portfolios.
Avoid for: health, banking for nervous users, children, anything that must feel gentle.

## Colours
| Role | Hex | Share |
|---|---|---|
| Concrete | `#D3D1CC` | 55% |
| Black | `#0C0C0C` | 30% |
| Red | `#E0261B` | 15% (large type and blocks) |

## Typography
- Display: Archivo Black or Anton; fallback `"Arial Black", Impact, sans-serif`. Tracking -0.05em, line height 0.82, words may break across lines with a hyphen.
- Body: Space Mono or `"Courier New", monospace`, or plain Arial, 15 to 16px.
- Labels such as `/index`, `[01]` in body type.

## Layout
Think slabs. Stack full-width blocks with no gaps, let type run off the page, leave one blank area awkwardly large. Alignment is hard left or deliberately colliding. Few levels: enormous, then small.

## Shapes and effects
Rectangles, thick rules, photocopy grain, halftone. No rounded corners, gradients, soft shadows, or cheerful colour.

## Imagery
Concrete towers from a low angle, bodies, wings, tools, in high-contrast black and white. Without photos, draw stark towers as polygons with rows of windows.

## CSS
```css
:root {
  --bg: #D3D1CC; --surface: #E6E4DF; --text: #0C0C0C;
  --primary: #0C0C0C; --on-primary: #FFFFFF; --secondary: #E0261B; --accent: #E0261B;
  --font-display: "Archivo Black", "Arial Black", Impact, sans-serif;
  --font-body: "Space Mono", "Courier New", monospace;
  --radius: 0; --border: 3px solid #0C0C0C; --shadow: none;
}
.slab { border-bottom: var(--border); margin: 0; font: 400 clamp(80px, 22vw, 320px)/.8 var(--font-display); letter-spacing: -.06em; text-transform: uppercase; color: var(--accent); }
.raw a { color: var(--text); text-decoration: underline; text-decoration-thickness: 3px; }
.windows { background: repeating-linear-gradient(0deg, transparent 0 14px, #0C0C0C 14px 20px), repeating-linear-gradient(90deg, #8C8A86 0 22px, #6E6C68 22px 26px); }
```

## Do and don't
- Do make one element uncomfortably large.
- Do keep navigation simple even when it looks raw.
- Don't add playful colours and offset shadows; that is Neubrutalism.
- Don't confuse raw with broken: links and forms must work.

## Accessibility
Black on concrete is strong. The red on concrete is only for very large type. Give raw links real underlines and visible focus.

## Tell it apart
- Neubrutalism is colourful, outlined and friendly.
- Swiss is equally bold but orderly and refined.
- Grunge damages the surface; Brutalism leaves it bare.
