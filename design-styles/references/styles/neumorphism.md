# Neumorphism

Also asked for as: soft UI, soft shadow UI, new skeuomorphism.

Controls look pressed out of, or into, one continuous soft surface.

## Signature
1. Element and background share the same colour.
2. Two shadows: light from the top left, dark to the bottom right.
3. Raised for "can be pressed", inset for "pressed" or "field".
4. One small vivid accent for active states.

## Use it for
Good for: smart-home panels, music players, clocks, calculators, concept screens with few controls.
Avoid for: long forms, data tables, public services, users with low vision unless contrast is improved.

## Colours
| Role | Hex | Share |
|---|---|---|
| Base | `#E4E8EE` | 85% |
| Light shadow | `#FFFFFF` | |
| Dark shadow | `#B4BDCA` | |
| Text | `#36404F` | 10% |
| Accent | `#D6394A` | 5% |

Dark version: base `#2C2F36`, light `#3A3E47`, dark `#1C1E23`, text `#E8EAEE`. Never start from pure white or black, because one of the shadows disappears.

## Typography
- Display and body: Poppins or Nunito Sans 500 to 600; fallback `"Segoe UI", "Helvetica Neue", sans-serif`. 16px body, 28 to 48px display.
- Plain, dark enough text. Embossed text is unreadable.

## Layout
Few, large, well-spaced elements: at least 24px between them so shadows do not collide. Grid of rounded tiles around one circular main control.

## Shapes and effects
Radius 16 to 32px or full circles. Shadow offset about 5% of the element size, blur twice the offset. Combine an outer ring and inset centre for dials.

## Imagery
Simple line icons in text or accent colour. For posters, model objects such as a moon or cup in the same material as the ground.

## CSS
```css
:root {
  --bg: #E4E8EE; --surface: #E4E8EE; --text: #36404F;
  --primary: #C42C3D; --on-primary: #FFFFFF; --secondary: #5A6577; --accent: #C42C3D;
  --font-display: "Poppins", "Segoe UI", "Helvetica Neue", sans-serif;
  --font-body: "Poppins", "Segoe UI", "Helvetica Neue", sans-serif;
  --radius: 24px; --border: 0 solid transparent; --shadow: 12px 12px 24px #B4BDCA, -12px -12px 24px #FFFFFF;
}
.raised { background: var(--bg); border-radius: var(--radius); box-shadow: var(--shadow); }
.inset { background: var(--bg); border-radius: var(--radius); box-shadow: inset 8px 8px 16px #B4BDCA, inset -8px -8px 16px #FFFFFF; }
.raised:active, .raised[aria-pressed="true"] { box-shadow: inset 6px 6px 12px #B4BDCA, inset -6px -6px 12px #FFFFFF; color: var(--accent); }
.raised:focus-visible { outline: 3px solid var(--text); outline-offset: 4px; }
```

## Do and don't
- Do keep one light direction for the whole screen.
- Do show state with colour, icon and text as well as depth.
- Don't add borders, textures or several accents.
- Don't make every element raised; most content should be flat.

## Accessibility
This is the style's weak point: shadows alone do not show where a control is. Add an accent icon, a label or a thin outline of `#7A8596` around controls, keep text at 4.5:1 and always show focus.

## Tell it apart
- Skeuomorphism imitates named materials; Neumorphism is one abstract material.
- Glassmorphism is transparent over colour; this is opaque in one colour.
- Minimalism is flat.
