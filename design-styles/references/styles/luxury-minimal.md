# Luxury Minimal

Also asked for as: quiet luxury, premium minimal, high-end brand look.

Minimalism with atmosphere. There is very little on the page, and each thing looks expensive.

## Signature
1. Large calm space in black, ivory or stone.
2. Refined type: thin high-contrast serif or widely spaced small capitals.
3. One sculpted object under dramatic, soft light.
4. A tiny metallic detail, such as a gold hairline.

## Use it for
Good for: perfume, jewellery, hotels, architecture, watches, fine dining, premium tech.
Avoid for: discounts, children, information-heavy pages.

## Colours
| Role | Hex | Share |
|---|---|---|
| Near black | `#0D0C0B` | 78% |
| Ivory | `#EFE9DF` | 15% |
| Warm grey | `#9A9186` | 5% |
| Gold | `#C5A46D` | 2% |

Light version: ivory ground, near-black text, gold only as a line.

## Typography
- Display: Cormorant Garamond 300, Bodoni Moda 400 or Italiana; fallback `Didot, "Times New Roman", serif`. 48 to 120px, line height 1.
- Body: Jost 300 to 400 or Montserrat 400, 15 to 16px, line height 1.8.
- Labels: capitals 12 to 13px with 0.25em tracking.

## Layout
One idea per screen. Text block no more than 30% of the width. Margins of 10% or more. Centred axis for ceremony, or low left for editorial calm. Slow pacing.

## Shapes and effects
Hairlines, one arc or circle, soft spotlight gradients, very fine grain. Slow fades of 600 to 900ms. No icons, badges, thick borders or bright buttons.

## Imagery
Close-ups with deep shadow: glass, stone, silk, skin, water. Without photos, model one form with gradients and a rim light.

## CSS
```css
:root {
  --bg: #0D0C0B; --surface: #171513; --text: #EFE9DF;
  --primary: #EFE9DF; --on-primary: #0D0C0B; --secondary: #9A9186; --accent: #C5A46D;
  --font-display: "Cormorant Garamond", Didot, "Times New Roman", serif;
  --font-body: "Jost", "Helvetica Neue", Arial, sans-serif;
  --radius: 0; --border: 1px solid #C5A46D; --shadow: none;
}
.spot { background: radial-gradient(ellipse 38% 46% at 50% 38%, #3A332A, transparent 70%), var(--bg); }
.label { font: 400 12px var(--font-body); letter-spacing: .25em; text-transform: uppercase; color: var(--secondary); }
.link { color: var(--text); text-decoration: none; border-bottom: 1px solid var(--accent); padding-bottom: 6px; }
```

## Do and don't
- Do spend detail on light and spacing.
- Do use gold as a line or tiny mark.
- Don't use shiny gold gradients everywhere; that becomes Art Deco or cheap.
- Don't write loud copy; one calm sentence is enough.

## Accessibility
Small, thin and spaced type is hard to read: keep body at weight 400 on dark, 15px or more, and grey text at 4.5:1. Give subtle links a clear hover and focus state.

## Tell it apart
- Minimalism is neutral and practical; this has mood and material.
- Art Deco is ornamented and symmetrical with frames.
- Cyberminimalism is technical, with sans type and neon.
