# Skeuomorphism

Also asked for as: realistic UI, early iPhone look, real materials interface.

Digital controls that look and behave like physical things, so people know what to do without instructions.

## Signature
1. Recognisable materials: leather, brushed metal, wood, paper, felt, glass.
2. One consistent light source with believable highlight, bevel and shadow.
3. Physical controls: knobs, switches, dials, pages, stitched labels.
4. Small details that prove it is real: screws, stitches, engraved letters.

## Use it for
Good for: music gear, instruments, calculators, games, notebooks, clocks, learning tools.
Avoid for: dense data, fast-changing content, very small screens.

## Colours
Take them from the material. Studio gear set:
| Role | Hex | Share |
|---|---|---|
| Walnut | `#5B3A22` | 25% |
| Aluminium | `#D5D7DA` | 35% |
| Dark panel | `#26282B` | 25% |
| Warm lamp | `#FFB347` | 5% |
| Cream dial | `#F2E8D0` | 10% |

## Typography
- Engraved labels: Barlow Semi Condensed or Roboto Condensed 600 capitals, 12 to 14px, with a 1px light line below the letter.
- Display: match the object, for example DM Serif Display on paper; fallback `Georgia, serif`.
- Body: `"Helvetica Neue", Arial, sans-serif`, 16px.

## Layout
Design an object, not a page: a radio, a diary, a mixing desk. Its edges form the frame. Group controls as an engineer would and leave space for a finger.

## Shapes and effects
Stack several shadows: contact, ambient and inner. Bevel edges with a light top line and dark bottom line. Conic gradients for turned metal, repeating gradients for brushed metal and wood grain. Pressed states move down and lose shadow.

## Imagery
No separate illustration is needed; the interface is the picture. Texture made with CSS or SVG noise.

## CSS
```css
:root {
  --bg: #5B3A22; --surface: #3A2415; --text: #F7EEDC;
  --primary: #26282B; --on-primary: #F2E8D0; --secondary: #F2E8D0; --accent: #FFB347;
  --font-display: "DM Serif Display", Georgia, serif;
  --font-body: "Barlow Semi Condensed", "Helvetica Neue", Arial, sans-serif;
  --radius: 18px; --border: 1px solid #1A1B1D; --shadow: 0 18px 30px rgba(0,0,0,.45), 0 2px 3px rgba(0,0,0,.5);
}
.brushed { color: #26282B; background: repeating-linear-gradient(90deg, rgba(255,255,255,.12) 0 1px, rgba(0,0,0,.05) 1px 3px), linear-gradient(#ECEEF0, #B9BCC1); box-shadow: var(--shadow), inset 0 1px 0 #FFF, inset 0 -2px 2px rgba(0,0,0,.3); }
.knob { border-radius: 50%; background: conic-gradient(#8E9196, #F4F5F6 12%, #8E9196 25%, #E6E7E9 37%, #83868B 50%, #F4F5F6 62%, #8E9196 75%, #E6E7E9 87%, #8E9196); box-shadow: 0 10px 14px rgba(0,0,0,.5), inset 0 1px 1px #FFF, 0 0 0 6px #26282B; }
.engraved { color: #3B3E43; text-shadow: 0 1px 0 rgba(255,255,255,.75); }
.wood { background: repeating-linear-gradient(92deg, rgba(0,0,0,.10) 0 2px, transparent 2px 9px, rgba(255,220,170,.06) 9px 12px), #5B3A22; }
```

## Do and don't
- Do keep one light direction everywhere.
- Do make the metaphor help: a dial should turn.
- Don't mix unrelated materials.
- Don't make people drag a knob precisely without a typed or stepped alternative.

## Accessibility
Use real buttons, sliders and labels underneath the look. Engraved text needs strong contrast; do not rely on the bevel. Touch targets at least 44px.

## Tell it apart
- Neumorphism keeps soft shadows but drops materials.
- Web 2.0 Gloss is shiny but not a real object.
- Steampunk adds a Victorian story.
