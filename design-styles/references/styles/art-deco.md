# Art Deco

Also asked for as: Great Gatsby style, 1920s glamour, Jazz Age, Miami deco.

The confident, luxurious style of the 1920s and 30s: machine-age geometry dressed for a party.

## Signature
1. Strict mirror symmetry around a central axis.
2. Sunbursts, fans, chevrons and stepped skyscraper outlines.
3. Metallic gold on black, navy, emerald or burgundy.
4. Tall, elegant display letters with very high or very low waists, widely spaced.

## Use it for
Good for: hotels, cocktail bars, weddings, theatre, jewellery, awards, chocolate, New Year events.
Avoid for: low-budget or casual brands, dense apps, technical content.

## Colours
| Role | Hex | Share |
|---|---|---|
| Midnight | `#0E1B2C` | 60% |
| Gold | `#D4AF61` | 20% |
| Cream | `#F5ECD7` | 12% |
| Jewel accent | `#8C1C2E` or `#0F5B4F` | 8% |

A gold gradient `#8F6B29, #F3DFA2, #B98C3B` suggests metal; use it on lines and large letters.

## Typography
- Display: Limelight for theatre glamour, Poiret One for thin elegance, or Federo; fallback `"Broadway", "Copperplate", "Century Gothic", serif`. Capitals, tracking 0.08 to 0.2em.
- Body: Josefin Sans 400, 17px, line height 1.55.
- Poiret One is a hairline face: use it above 40px only.

## Layout
One central column. Frame the page with double or triple lines and stepped corners. Stack: ornament, small line, large title, thin rule with a diamond, details. Leave generous margins between frame and text.

## Shapes and effects
Repeating radiating lines, scallops, zigzags, nested arches, stepped pyramids. Smooth airbrushed gradients on large shapes. Use thin and thick line pairs. No hand-drawn wobble.

## Imagery
Stylised silhouettes: skyscrapers, ocean liners, long cars, dancers, palms, champagne. Light beams cross the sky. Shade with smooth gradients, not outlines.

## CSS
```css
:root {
  --bg: #0E1B2C; --surface: #14263C; --text: #F5ECD7;
  --primary: #D4AF61; --on-primary: #0E1B2C; --secondary: #8C1C2E; --accent: #D4AF61;
  --font-display: "Limelight", "Broadway", "Copperplate", "Century Gothic", serif;
  --font-body: "Josefin Sans", "Century Gothic", "Gill Sans", sans-serif;
  --radius: 0; --border: 2px solid #D4AF61; --shadow: none;
}
.frame { border: var(--border); outline: 1px solid var(--primary); outline-offset: 8px; padding: 64px; text-align: center;
  clip-path: none; }
.sunburst { background: repeating-conic-gradient(from -90deg at 50% 100%, var(--primary) 0 2deg, transparent 2deg 9deg); }
.gold-text { background: linear-gradient(180deg, #8F6B29, #F3DFA2 45%, #B98C3B); -webkit-background-clip: text; background-clip: text; color: transparent; }
.fan { background: repeating-radial-gradient(circle at 50% 100%, transparent 0 10px, var(--primary) 10px 12px); }
```

## Do and don't
- Do commit to symmetry, including the ornaments.
- Do repeat one motif (fan or chevron) instead of collecting many.
- Don't use bright yellow for gold.
- Don't mix in flowers or vines; that is Art Nouveau.

## Accessibility
Cream and gold on midnight pass. Gold on cream fails: use midnight text there. Gradient text needs its darkest stop checked, and a solid colour fallback.

## Tell it apart
- Art Nouveau curves like plants; Art Deco is ruled with straight lines and arcs.
- Luxury Minimal is mostly empty; Art Deco is richly framed.
- Steampunk has brass too, but with gears and engraving.
