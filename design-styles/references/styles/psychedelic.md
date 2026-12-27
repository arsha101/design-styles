# Psychedelic

Also asked for as: 60s poster, trippy, hippie concert poster, Fillmore style, liquid lettering.

The concert posters of the later 1960s. Colours vibrate, letters melt, and reading slowly is part of the trip.

## Signature
1. Letters stretched and swollen until they fill a shape completely.
2. Vibrating pairs of colours with equal brightness.
3. Rippling parallel lines radiating from a centre.
4. Eyes, faces, flowers, mushrooms and suns in flowing hair or smoke.

## Use it for
Good for: concerts, festivals, records, kombucha, apparel, meditation with humour, anniversaries of the 1960s.
Avoid for: medical, finance, dense information, people sensitive to strong patterns.

## Colours
| Role | Hex | Share |
|---|---|---|
| Deep violet | `#3B0F6F` | 25% |
| Hot orange | `#FF6A13` | 25% |
| Magenta | `#E6148C` | 20% |
| Turquoise | `#12B5A6` | 15% |
| Sun yellow | `#FFC91F` | 15% |

An earthier set: `#E8862E #B5432A #2E6E73 #1E2B4F #F0C988`.

## Typography
- Display: Chicle, Spicy Rice, Emilys Candy or Mystery Quest, warped with SVG paths or an envelope; fallback `"Cooper Black", "Arnold Boecklin", Georgia, serif`. Capitals, no space between lines.
- Body: Josefin Sans 600 or Jost, 17px, on a calm solid shape.

## Layout
Symmetrical radiating composition. Picture in the centre, letters as bands that follow its outline to the edges. No straight lines except the frame.

## Shapes and effects
Wavy concentric contours, melting drips, mirrored halves, spirals. Flat colours, sharp borders. Slow colour or wave animation if any.

## Imagery
Faces with flowing hair, eyes with rays, butterflies, moons, flowers. One surreal change, such as a head opening into a landscape.

## CSS
```css
:root {
  --bg: #3B0F6F; --surface: #FFC91F; --text: #FFE9B0;
  --primary: #FFC91F; --on-primary: #3B0F6F; --secondary: #FF6A13; --accent: #E6148C;
  --font-display: "Chicle", "Cooper Black", Georgia, serif;
  --font-body: "Josefin Sans", "Century Gothic", sans-serif;
  --radius: 48% 52% 60% 40% / 55% 45% 55% 45%; --border: 0 solid transparent; --shadow: none;
}
.ripple { background: repeating-radial-gradient(circle at 50% 45%, #FF6A13 0 18px, #E6148C 18px 36px, #3B0F6F 36px 54px, #12B5A6 54px 66px); filter: url(#wave); }
.on-surface { background: var(--surface); color: #3B0F6F; }
/* <filter id="wave"><feTurbulence type="turbulence" baseFrequency=".006 .012" numOctaves="1" seed="4"/><feDisplacementMap in="SourceGraphic" scale="90"/></filter> */
```

## Do and don't
- Do warp the title to fit its space; an unwarped font is not enough.
- Do repeat date and place in a calm, readable block.
- Don't use soft browns and simple stripes; that is 70's Retro.
- Don't use digital noise or neon green; that is Acid.

## Accessibility
Vibrating colours and moving ripples can cause discomfort. Keep strong patterns still, away from text, and offer a plain version. Yellow on violet passes.

## Tell it apart
- Art Nouveau inspired it but is muted and botanical.
- 70's Retro is mellow with clear letters.
- Acid is digital, harsher and rooted in rave.
