# Maximalism

Also asked for as: more is more, busy collage poster, loud pattern design.

A rich overload that is still directed. Colour, pattern, pictures and type all compete, and the designer decides who wins.

## Signature
1. Every area is active; hardly any blank space.
2. Several patterns touching each other.
3. Oversized type layered over and under images.
4. Saturated contrasting colours, repeated around the page to tie it together.

## Use it for
Good for: fashion, festivals, wallpaper, food, album covers, cultural brands, celebrations.
Avoid for: dense tasks, emergency information, calm products.

## Colours
| Role | Hex | Share |
|---|---|---|
| Red | `#EE3B33` | 25% |
| Cobalt | `#2334C9` | 20% |
| Hot pink | `#FF5FA8` | 15% |
| Marigold | `#FFB000` | 15% |
| Emerald | `#0B7A4B` | 10% |
| Cream / black | `#FFF3E0` / `#120C12` | 15% |

## Typography
- Display: Six Caps, Anton or Bodoni Moda 900 at giant size, plus one contrasting face such as Shrikhand; fallback `Impact, "Bodoni MT", serif`.
- Body: Archivo 600, 16px, on solid labels.
- Two or three display faces at most, repeated consistently.

## Layout
Choose one hero and give it twice the size of anything else. Build three depths: pattern, picture, type. Fill gaps with smaller echoes of the same motifs. Frame it all with a patterned border.

## Shapes and effects
Stripes against florals against dots, scribbles in neon, stickers, cut-outs with outlines, overlaps, mirrored repeats. Texture is welcome. Edges stay crisp so layers separate.

## Imagery
Fruit, flowers, animals, faces, objects, all cropped large and recoloured. A black-and-white cut-out against colour gives the eye a rest.

## CSS
```css
:root {
  --bg: #EE3B33; --surface: #FFF3E0; --text: #120C12;
  --primary: #2334C9; --on-primary: #FFFFFF; --secondary: #FF5FA8; --accent: #FFB000;
  --font-display: "Anton", Impact, "Arial Black", sans-serif;
  --font-body: "Archivo", "Arial", sans-serif;
  --radius: 0; --border: 6px solid #120C12; --shadow: none;
}
.p-stripe { background: repeating-linear-gradient(45deg, var(--accent) 0 16px, var(--secondary) 16px 32px); }
.p-dot { background: radial-gradient(circle, var(--surface) 34%, transparent 36%) 0 0/36px 36px, var(--primary); }
.p-scale { background: radial-gradient(circle at 50% 100%, #0B7A4B 0 30%, var(--accent) 31% 45%, #0B7A4B 46% 62%, transparent 63%) 0 0/60px 30px, var(--surface); }
.label { background: var(--surface); color: var(--text); border: var(--border); padding: 10px 16px; }
```

## Do and don't
- Do repeat each colour in at least three places.
- Do keep one clear winner in size.
- Don't scale everything the same; that becomes noise.
- Don't leave text straight on pattern.

## Accessibility
Put all information on solid labels. Black on cream, pink and marigold passes; white on cobalt passes. Offer a calm version for motion.

## Tell it apart
- Memphis uses a small set of shapes with air between them.
- Post-Modernism quotes history with irony.
- Punk is rough and angry; Maximalism is generous.
