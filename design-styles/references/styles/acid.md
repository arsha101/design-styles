# Acid

Also asked for as: acid graphics, rave flyer, techno poster, neo-rave, Y3K club.

Club and streetwear graphics with corrosive colour. Digital, sharp and a little hostile.

## Signature
1. Acid green or yellow-green against black or a sour clashing tone.
2. Spiky, melted or stretched symbols, like a star that has been burnt.
3. Distorted extended type next to tiny technical text.
4. Eroded, scanned or thermal textures.

## Use it for
Good for: techno nights, streetwear, energy drinks, digital art, underground media, tattoos.
Avoid for: families, health, heritage, long reading.

## Colours
| Role | Hex | Share |
|---|---|---|
| Black | `#0A0B08` | 45% |
| Acid green | `#C8FF00` | 30% |
| Sour pink | `#E58BD0` | 10% |
| Dirty cyan | `#6CC3DC` | 10% |
| Grey | `#A7ABA0` | 5% |

## Typography
- Display: Climate Crisis, Rubik Wet Paint, Unbounded 900 or New Rocker, stretched or warped; fallback `"Arial Black", Impact, sans-serif`.
- Body: Space Mono or Space Grotesk, 13 to 16px, small and exact.
- Contrast of huge warped word and tiny neat text is essential.

## Layout
One aggressive central symbol, title stretched across an edge, small text blocks in corners and margins. Break symmetry with a smear or a repeated label. Little middle ground.

## Shapes and effects
Tribal spikes, blobs, smileys, barbed lines, warped checkerboards, thermal gradients, high-contrast scan texture. Use `feTurbulence` displacement on shapes, threshold effects on pictures.

## Imagery
Eyes, insects, flowers, faces in silhouette, liquids, all pushed to two colours.

## CSS
```css
:root {
  --bg: #0A0B08; --surface: #C8FF00; --text: #F0F5E0;
  --primary: #C8FF00; --on-primary: #0A0B08; --secondary: #E58BD0; --accent: #6CC3DC;
  --font-display: "Climate Crisis", "Arial Black", Impact, sans-serif;
  --font-body: "Space Mono", Consolas, monospace;
  --radius: 0; --border: 1px solid #C8FF00; --shadow: none;
}
.on-surface { background: var(--surface); color: var(--on-primary); }
.stretch { display: inline-block; transform: scale(1, 2.4); transform-origin: top; }
.melt { filter: url(#melt); }
/* <filter id="melt"><feTurbulence type="fractalNoise" baseFrequency=".012 .03" numOctaves="2" seed="7"/><feDisplacementMap in="SourceGraphic" scale="55"/></filter>
   Spikes: polygon with 16 to 28 points alternating between a long and a very short radius */
```

## Do and don't
- Do let one sour colour dominate.
- Do keep the small text neat; it makes the chaos look intended.
- Don't use rainbow neon.
- Don't warp the date and address.

## Accessibility
Acid green and black pass strongly in both directions. Pure acid backgrounds tire the eyes, so keep reading text on black. No strobing.

## Tell it apart
- Psychedelic is warm, hand-drawn and from the 1960s.
- Glitch shows data errors; Acid shows corrosion and spikes.
- Grunge is dusty paper; Acid is a screen in a dark club.
