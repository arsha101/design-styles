# Blueprint

Also asked for as: architectural drawing, cyanotype plan, technical drawing, white line on blue.

The look of engineering drawings copied as white lines on blue paper: precise, planned and quietly romantic.

## Signature
1. Saturated blue ground with a fine lighter grid.
2. White line drawing in two or three line weights, no fills.
3. Dimension lines, arrows, section marks and notes.
4. Border frame with a title block in the lower right corner.

## Use it for
Good for: architecture, construction, makers, product launches, roadmaps, engineering education.
Avoid for: food, fashion glamour, emotional stories.

## Colours
| Role | Hex | Share |
|---|---|---|
| Blueprint blue | `#173FA3` | 82% |
| Grid | `#4A6CC4` | 5% |
| White line | `#FFFFFF` | 11% |
| Pale blue | `#BFD0FF` | 2% |

An optional pencil red `#FF8A7A` for one correction mark.

## Typography
- Labels and body: Share Tech Mono, Courier Prime, or the drafting-like Architects Daughter for notes; fallback `Consolas, "Courier New", monospace`. Capitals, 13 to 16px.
- Display: Josefin Sans 400 to 600 capitals with 0.2em tracking; fallback `"Century Gothic", sans-serif`.

## Layout
One main drawing (elevation, plan or exploded view) within a double frame. Notes connected by leader lines. Title block table: project, drawing number, scale, date. The grid sets all positions.

## Shapes and effects
Solid, dashed (hidden edges) and dash-dot (centre lines) strokes. Arrowheads, circles with section letters, hatching for cut material. Slight fold marks at most. No shadows and no fills except hatching.

## Imagery
Any subject shown as a technical drawing: a cup with dimensions, a market stall in elevation, an app screen as a plan. Convert photos to white edges on blue.

## CSS
```css
:root {
  --bg: #173FA3; --surface: #12338A; --text: #FFFFFF;
  --primary: #FFFFFF; --on-primary: #173FA3; --secondary: #BFD0FF; --accent: #FF8A7A;
  --font-display: "Josefin Sans", "Century Gothic", sans-serif;
  --font-body: "Share Tech Mono", Consolas, "Courier New", monospace;
  --radius: 0; --border: 1.5px solid #FFFFFF; --shadow: none;
}
.sheet { background: linear-gradient(rgba(255,255,255,.2) 1px, transparent 1px) 0 0/100px 100px, linear-gradient(90deg, rgba(255,255,255,.2) 1px, transparent 1px) 0 0/100px 100px, linear-gradient(rgba(255,255,255,.08) 1px, transparent 1px) 0 0/20px 20px, linear-gradient(90deg, rgba(255,255,255,.08) 1px, transparent 1px) 0 0/20px 20px, var(--bg); }
.frame { border: 3px solid #FFF; outline: 1px solid #FFF; outline-offset: 6px; margin: 28px; }
/* SVG lines: outline 3px, detail 1.5px, dimension 1px; hidden edge stroke-dasharray="8 5"; centre line "18 5 3 5" */
```

## Do and don't
- Do measure real things: capacity, hours, distance, steps.
- Do keep three line weights and use them consistently.
- Don't fill shapes with colour.
- Don't use navy so dark that it stops reading as paper.

## Accessibility
White on this blue passes. Keep notes at 14px or more, and stop the grid behind small text. Describe the drawing in its alternative text.

## Tell it apart
- Tech Spec is data and labels on neutral grey.
- Cyberminimalism is nearly empty and glowing.
- Skeuomorphism shows finished materials; Blueprint shows the plan.
