# Pop Art

Also asked for as: comic book style, Lichtenstein look, Warhol style, retro comic.

A 1950s and 60s art movement that borrowed the look of adverts, comics and packaging, and treated ordinary products as icons.

## Signature
1. Ben-Day dots in place of shading.
2. Thick black outlines with flat primary colours.
3. Bursts and speech balloons with short sound words.
4. The same ordinary object repeated in different colours.

## Use it for
Good for: food, sales, launches, youth events, stickers, beauty, social posts.
Avoid for: serious news, sympathy, calm services.

## Colours
| Role | Hex | Share |
|---|---|---|
| Yellow | `#FFD90F` | 30% |
| Red | `#E4141E` | 25% |
| Blue | `#0A62C9` | 15% |
| White | `#FFFFFF` | 20% |
| Black | `#0B0B0B` | 10% |

## Typography
- Display: Bangers or Luckiest Guy, slanted, white or yellow with black outline; fallback `Impact, "Comic Sans MS", sans-serif`.
- Body: Comic Neue 700 or Archivo 600, 17px, in caption boxes.
- Outline thickness should match the drawing's lines.

## Layout
Comic panels with black gutters, or a 2x2 or 3x3 repeat of one object. One burst breaks out of its panel. Everything big, close and cropped.

## Shapes and effects
Starbursts, speech tails, speed lines, dot screens with visible dots (8 to 14px), hard offset shadows. No gradients, no blur.

## Imagery
Everyday items drawn boldly: cans, fruit, lipstick, phones, cups. Invent the product and character; do not copy real logos, celebrity portraits or a known artist's picture.

## CSS
```css
:root {
  --bg: #FFD90F; --surface: #FFFFFF; --text: #0B0B0B;
  --primary: #E4141E; --on-primary: #FFFFFF; --secondary: #0A62C9; --accent: #FFD90F;
  --font-display: "Bangers", Impact, "Comic Sans MS", sans-serif;
  --font-body: "Comic Neue", "Comic Sans MS", Arial, sans-serif;
  --radius: 0; --border: 5px solid #0B0B0B; --shadow: 8px 8px 0 #0B0B0B;
}
.dots { background: radial-gradient(circle, var(--primary) 30%, transparent 32%) 0 0/12px 12px, var(--surface); }
.burst { background: var(--primary); clip-path: polygon(50% 0, 60% 22%, 80% 8%, 78% 32%, 100% 34%, 83% 52%, 98% 72%, 74% 72%, 74% 96%, 54% 80%, 38% 100%, 32% 76%, 8% 84%, 18% 60%, 0 46%, 22% 38%, 12% 14%, 38% 24%); }
.pow { color: var(--accent); -webkit-text-stroke: 3px var(--text); paint-order: stroke fill; transform: rotate(-6deg); }
```

## Do and don't
- Do keep dots large enough to see as dots.
- Do use the humour of advertising language.
- Don't shade with gradients.
- Don't use soft pastel; that is Bubbleglam.

## Accessibility
Black on yellow and white on red or blue pass. Put text in solid boxes, never on dots. Outlined display words need plain text for screen readers.

## Tell it apart
- Type Doodles centre on drawn words; Pop Art centres on objects and comic panels.
- Neubrutalism also has black outlines but is an interface style without dots.
- 80's Editorial uses dots over photos within a magazine grid.
