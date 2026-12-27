# Italo Disco

Also asked for as: 80s European disco, space disco sleeve, Eurodisco glam.

The record-sleeve look of 1980s European dance music: airbrushed glamour, polished metal and outer space.

## Signature
1. Airbrushed gradients on spheres, faces and lettering.
2. Rainbow bands that loop, orbit or wrap a sphere.
3. Bold italic lettering with a swash or star glint.
4. Black or deep space background with metallic violet and gold.

## Use it for
Good for: dance nights, record labels, cocktail bars, fashion, roller rinks, party invitations.
Avoid for: sober brands, dense information, rustic products.

## Colours
| Role | Hex | Share |
|---|---|---|
| Vinyl black | `#141118` | 45% |
| Violet metal | `#8C6BC8` | 15% |
| Magenta | `#E0368C` | 12% |
| Pale gold | `#E3D08E` | 13% |
| Rainbow | `#E5402F #F28A2A #F6D13A #58B55B #2F8FCB` | 15% |

## Typography
- Display: Playball for a swash, Bodoni Moda 800 italic or Racing Sans One; fallback `"Bookman Old Style", Georgia, serif`. Slanted, tight, sometimes with an oversized first and last letter.
- Body: Jost or Kumbh Sans 400, 16px, spaced capitals for credits.

## Layout
Square record-sleeve logic: large glossy object in the centre, title across the top, credits small at the bottom, thin frame. Curves sweep the eye around the object.

## Shapes and effects
Shaded spheres with a small highlight, orbit rings, concentric rainbow arcs, star glints, laser beams, mirror-ball tiles. Smooth radial gradients. Sleeve wear (faint ring) is a nice extra.

## Imagery
Glamorous profiles with bold make-up, lips, sunglasses, planets, mirror balls, synthesizers, sports cars. Draw as smooth gradients, not outlines.

## CSS
```css
:root {
  --bg: #141118; --surface: #221B2C; --text: #F4ECD8;
  --primary: #E3D08E; --on-primary: #141118; --secondary: #E0368C; --accent: #8C6BC8;
  --font-display: "Playball", "Bookman Old Style", Georgia, serif;
  --font-body: "Jost", "Century Gothic", Arial, sans-serif;
  --radius: 999px; --border: 1px solid #E3D08E; --shadow: 0 0 40px rgba(140,107,200,.5);
}
.sphere { border-radius: 50%; background: radial-gradient(circle at 34% 28%, #FFF 0 3%, #D9C6F5 12%, #8C6BC8 42%, #2B1B4A 82%); }
.rainbow { border-radius: 50%; background: radial-gradient(circle, transparent 50%, #2F8FCB 50% 55%, #58B55B 55% 60%, #F6D13A 60% 65%, #F28A2A 65% 70%, #E5402F 70% 71%, transparent 71%); }
.glint { width: 60px; aspect-ratio: 1; background: radial-gradient(ellipse 50% 3% , #FFF, transparent), radial-gradient(ellipse 3% 50%, #FFF, transparent); }
```

## Do and don't
- Do make one object look touchably glossy.
- Do add human glamour: a face, lips or a dancer.
- Don't use a neon floor grid and sunset; that is Synthwave.
- Don't use brown and mustard; that is 70's Retro.

## Accessibility
Cream and gold on black pass. Do not set text across the rainbow. Limit flashing sparkle animation.

## Tell it apart
- Synthwave is about machines and roads; Italo Disco is about the dance floor.
- 70's Retro is matt and earthy; this is polished.
- Chromecore is cold liquid metal without the rainbow and romance.
