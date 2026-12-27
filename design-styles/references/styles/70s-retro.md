# 70's Retro

Also asked for as: seventies, groovy, disco poster, boho retro, hippie vintage.

A warm, nostalgic look back at the 1970s: sunshine colours, fat curves and good vibes.

## Signature
1. Parallel stripes in three to five warm colours that bend around corners.
2. Plump, curvy lettering with soft serifs or bubble shapes.
3. Mustard, orange, brown and cream.
4. Suns, daisies, records and rainbows, printed with a slightly worn texture.

## Use it for
Good for: music, coffee, festivals, food trucks, apparel, vinyl shops, wellness with humour.
Avoid for: finance, medical, high-tech, formal events.

## Colours
| Role | Hex | Share |
|---|---|---|
| Cream | `#F8E8C8` | 35% |
| Mustard | `#E5A823` | 20% |
| Orange | `#DE6B1F` | 18% |
| Rust | `#A63A1C` | 12% |
| Chocolate | `#4A2412` | 15% |

Optional cool note: faded teal `#4F8A82`.

## Typography
- Display: Caprasimo or Chango for Cooper-style plumpness, Shrikhand for slanted swagger; fallback `"Cooper Black", "Bookman Old Style", Georgia, serif`. Line height 0.95, tight.
- Body: DM Sans or Karla 500, 17px.
- Arch the title, or repeat it three times as an echo of coloured outlines.

## Layout
Big central title with stripes flowing from one edge, around the title, off another edge. Badge or sticker clusters work well. Rounded frame with cream border like a record sleeve.

## Shapes and effects
Concentric arches, bent stripes with round corners, sunbursts, daisies, bubbles. Stacked offset copies of type as a chunky shadow. Light grain and faded ink. No neon, no gloss.

## Imagery
Turntables, vinyl, vans, sunsets, mushrooms, sunglasses, roller skates as simple flat drawings. Photos go in grainy duotone (navy on mustard).

## CSS
```css
:root {
  --bg: #F8E8C8; --surface: #FFF4DC; --text: #4A2412;
  --primary: #A63A1C; --on-primary: #FFF4DC; --secondary: #DE6B1F; --accent: #E5A823;
  --font-display: "Caprasimo", "Cooper Black", "Bookman Old Style", Georgia, serif;
  --font-body: "DM Sans", Verdana, sans-serif;
  --radius: 28px; --border: 0 solid #4A2412; --shadow: none;
}
.echo { color: var(--surface); text-shadow: 3px 3px 0 var(--accent), 6px 6px 0 var(--secondary), 9px 9px 0 var(--primary), 12px 12px 0 var(--text); }
.arch { aspect-ratio: 2 / 1; background: radial-gradient(circle at 50% 100%, var(--bg) 0 24%, var(--accent) 24% 34%, var(--secondary) 34% 44%, var(--primary) 44% 54%, var(--text) 54% 64%, transparent 64%); }
```

## Do and don't
- Do run the stripes continuously from edge to edge.
- Do keep every colour warm and a little brown.
- Don't use swirling, eye-straining contrasts; that is Psychedelic.
- Don't set body copy in the plump face.

## Accessibility
Chocolate on cream passes everywhere. Orange and mustard text fail on cream, so use them as fills behind chocolate text.

## Tell it apart
- Mid-Century Modern is lighter, thinner and more tasteful.
- Psychedelic melts and vibrates; 70's Retro is mellow and readable.
- Italo Disco is glossy and electronic.
