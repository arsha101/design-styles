# Neubrutalism

Also asked for as: neo-brutalism, neubrutalist UI, thick outline web design.

A digital style of the 2020s that takes Brutalism's bluntness and makes it colourful and friendly.

## Signature
1. Thick solid black outline on every element (3 to 5px).
2. Hard offset shadow with no blur.
3. Flat, saturated colours in big blocks.
4. Plain, slightly quirky type and undecorated controls.

## Use it for
Good for: startups, creator tools, portfolios, courses, stickers, social posts, landing pages.
Avoid for: luxury, condolences, medical, dense enterprise screens.

## Colours
| Role | Hex | Share |
|---|---|---|
| Warm white | `#FFF6E5` | 40% |
| Yellow | `#FFD23F` | 20% |
| Violet | `#A684FF` | 15% |
| Orange red | `#FF6B4A` | 12% |
| Mint | `#5CE0A5` | 8% |
| Black | `#000000` | outlines |

## Typography
- Display: Lexend Mega, Bricolage Grotesque 800 or Archivo Black; fallback `"Arial Black", Arial, sans-serif`.
- Body: Space Grotesk or Lexend 500, 16 to 18px.
- Left aligned, no letterspacing tricks.

## Layout
Boxes on a simple grid with generous gaps. Cards may tilt 1 to 3 degrees or overlap one corner. Sections change background colour with a black line between them. Marquee strips are common.

## Shapes and effects
Outline, offset shadow, starbursts, smileys, cursors, simple window frames. Radius is 0 or one fixed value (for example 12px). On hover the element moves into its shadow. No gradient, blur or transparency.

## Imagery
Flat drawings with the same outline thickness as the interface. Photos are cut out with a black outline or put in a box.

## CSS
```css
:root {
  --bg: #FFF6E5; --surface: #FFFFFF; --text: #000000;
  --primary: #FFD23F; --on-primary: #000000; --secondary: #A684FF; --accent: #FF6B4A;
  --font-display: "Bricolage Grotesque", "Arial Black", Arial, sans-serif;
  --font-body: "Space Grotesk", Arial, sans-serif;
  --radius: 12px; --border: 4px solid #000000; --shadow: 8px 8px 0 #000000;
}
.card, .btn { border: var(--border); border-radius: var(--radius); box-shadow: var(--shadow); background: var(--surface); }
.btn { background: var(--primary); color: var(--on-primary); padding: 14px 24px; font: 700 18px var(--font-body); transition: transform .12s, box-shadow .12s; }
.btn:hover { transform: translate(4px, 4px); box-shadow: 4px 4px 0 #000; }
.btn:active { transform: translate(8px, 8px); box-shadow: none; }
.btn:focus-visible { outline: 4px solid #1D4ED8; outline-offset: 4px; }
```

## Do and don't
- Do use one outline width and one shadow offset everywhere.
- Do use black text on all colours.
- Don't soften shadows or add gradients.
- Don't use grey concrete and giant cropped type; that is Brutalism.

## Accessibility
Among the easiest styles to make accessible: black on these colours passes. Make focus different from the normal outline, since everything already has one.

## Tell it apart
- Brutalism is raw, grey and severe.
- Pop Art has dots, bursts and comic drawing.
- Memphis is pattern-led and rarely boxed.
