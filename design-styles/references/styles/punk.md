# Punk

Also asked for as: punk zine, ransom note, DIY flyer, 1977 London punk.

Made fast with scissors, glue, a marker and a photocopier in the 1970s punk scene. Attitude matters more than finish.

## Signature
1. Ransom-note words: each letter a separate scrap with its own font and tilt.
2. Hard black and white plus one or two violent colours (red, hot pink, yellow).
3. Crude cut-outs, safety pins, tape and marker strokes.
4. A slogan, not a description.

## Use it for
Good for: gigs, zines, protest, streetwear, indie games, student events.
Avoid for: corporate reports, luxury, care services.

## Colours
| Role | Hex | Share |
|---|---|---|
| Photocopy white | `#F5F3EC` | 35% |
| Black | `#0B0B0B` | 35% |
| Red | `#E3151C` | 20% |
| Hot pink or yellow | `#FF2E88` / `#FFE500` | 10% |

## Typography
- Ransom letters: rotate through Anton, Alfa Slab One, Special Elite, Abril Fatface, Archivo Black; fallback mixes Impact, Georgia, Courier New.
- Marker: Permanent Marker or Rock Salt; fallback `"Comic Sans MS", cursive`.
- Body: Special Elite or Courier, 15 to 16px, as if typed and pasted.

## Layout
No grid. Paste blocks at angles between -8 and 8 degrees, overlap edges, fill the page. One face or object in the middle takes the abuse. Strips of typed text go on black or white labels.

## Shapes and effects
Jagged cut paper, tape, staples, halftone and photocopy streaks, dripping brush strokes, crossed-out words, spiky bursts. Hard edges, no soft shadow.

## Imagery
High-contrast photocopied faces with eyes covered by a bar, skulls, fists, spikes, safety pins. Do not deface a real, identifiable person.

## CSS
```css
:root {
  --bg: #F5F3EC; --surface: #FFFFFF; --text: #0B0B0B;
  --primary: #E3151C; --on-primary: #FFFFFF; --secondary: #0B0B0B; --accent: #FFE500;
  --font-display: "Permanent Marker", "Comic Sans MS", cursive;
  --font-body: "Special Elite", "Courier New", monospace;
  --radius: 0; --border: 3px solid #0B0B0B; --shadow: none;
}
.ransom span { display: inline-block; padding: .02em .14em; margin: .03em; font-size: 88px; line-height: 1; }
.ransom span:nth-child(4n+1) { background: #0B0B0B; color: #fff; font-family: Anton; transform: rotate(-6deg); }
.ransom span:nth-child(4n+2) { background: #fff; outline: 2px solid #0B0B0B; font-family: "Alfa Slab One"; transform: rotate(4deg); }
.ransom span:nth-child(4n+3) { background: var(--primary); color: #fff; font-family: "Special Elite"; transform: rotate(-3deg) translateY(6px); }
.ransom span:nth-child(4n) { background: var(--accent); color: #0B0B0B; font-family: "Abril Fatface"; transform: rotate(7deg); }
```

## Do and don't
- Do vary font, size, background and angle for each ransom letter.
- Do write short, angry or funny copy.
- Don't tidy the spacing.
- Don't blur or fade; punk is sharp.

## Accessibility
Give the ransom word an `aria-label` and hide the separate letters. Black on white, white on red and black on yellow pass.

## Tell it apart
- Grunge is dirtier, darker and sadder.
- Constructivism uses the same red and black but with engineered order.
- New Wave keeps the energy and swaps anger for playful colour.
