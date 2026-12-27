# Vector Minimalism

Also asked for as: flat illustration, simple vector art, geometric logo marks, boho vector print.

Clean flat drawing with simple shapes and solid colour, sharp at any size.

## Signature
1. Few smooth, geometric shapes without outlines.
2. Three to five solid colours.
3. Repeated or rotated elements that make neat symbols.
4. Friendly balance with generous margins.

## Use it for
Good for: icons, logos, onboarding, explainers, infographics, wall prints, packaging.
Avoid for: realism, gritty stories, complex emotion.

## Colours
| Role | Hex | Share |
|---|---|---|
| Oat | `#F6EDE3` | 55% |
| Terracotta | `#B4461F` | 18% |
| Clay | `#E0A36F` | 12% |
| Leaf ink | `#1F2A2A` | 15% |

Any calm set works: keep one dark, one mid, one light and one accent.

## Typography
- Display and body: Poppins, Outfit or Figtree; fallback `"Avenir Next", "Segoe UI", sans-serif`. Display 600, body 400 at 17px.
- Type is quiet, rounded and separate from the drawing.

## Layout
Centred or on a simple thirds grid. One illustration, or a regular grid of symbols. Same margin around everything.

## Shapes and effects
Circles, arcs, leaves, half-suns, concentric arches. Build from a grid (for example 24 units) with a few corner radii. Shade with one darker flat shape if needed. No gradient, texture, shadow or fine detail.

## Imagery
Reduce each subject to 5 to 12 shapes. Remove faces' details. Show depth by overlap and tone.

## CSS
```css
:root {
  --bg: #F6EDE3; --surface: #FFFFFF; --text: #1F2A2A;
  --primary: #A63F1B; --on-primary: #FFFFFF; --secondary: #E0A36F; --accent: #B4461F;
  --font-display: "Poppins", "Avenir Next", "Segoe UI", sans-serif;
  --font-body: "Poppins", "Avenir Next", "Segoe UI", sans-serif;
  --radius: 20px; --border: 0 solid transparent; --shadow: none;
}
.arches { aspect-ratio: 1/1.2; border-radius: 999px 999px 0 0; border: 3px solid var(--text); box-shadow: inset 0 0 0 14px var(--bg), inset 0 0 0 17px var(--text), inset 0 0 0 31px var(--bg), inset 0 0 0 34px var(--text); }
/* Symbol: draw one petal, then repeat: <use href="#petal" transform="rotate(45 50 50)"/> for each step */
```

## Do and don't
- Do align curves and gaps to one grid.
- Do test the drawing at 24px and at 1000px.
- Don't add outlines, noise or perspective.
- Don't use stock-looking people with tiny heads and giant limbs.

## Accessibility
Neighbouring shapes should differ in lightness, not only hue. Give SVGs a title, or hide them if decorative.

## Tell it apart
- Minimalism is about empty space; this is about simple drawing.
- Bauhaus uses strict primaries and black bars.
- Mid-Century Modern has quirky, irregular shapes.
