# Bubbleglam

Also asked for as: bubblegum style, candy pink, kawaii pop, cute pastel.

Sweet, glossy and flirty: bubblegum packaging, kawaii charm and beauty adverts in one pink cloud.

## Signature
1. Pink on pink, with candy accents.
2. Puffy rounded letters and pill shapes.
3. Bubbles, gum, hearts, bows and glitter.
4. A glamorous touch: lips, lashes, gloss, a retro diner.

## Use it for
Good for: beauty, sweets, bakery, party invitations, teen fashion, pets, stickers.
Avoid for: finance, serious news, rugged products.

## Colours
| Role | Hex | Share |
|---|---|---|
| Marshmallow | `#FFE8F1` | 40% |
| Bubblegum | `#FF8DBD` | 25% |
| Cherry pink | `#C4125F` | 15% |
| Mint | `#B9F0DC` | 10% |
| Butter | `#FFF0A8` | 10% |

## Typography
- Display: Chango, Bagel Fat One or Titan One; fallback `"Arial Rounded MT Bold", "Cooper Black", sans-serif`. Tight, puffy, slightly arched.
- Body: Nunito or Quicksand 600 to 700, 17px, line height 1.5.

## Layout
Centred and bouncy. One big bubble or lips as hero, title overlapping it, pill labels around. Use generous padding and scalloped edges. Collage with torn-paper edges adds glamour.

## Shapes and effects
Circles, pills, scallops, hearts, bows, sparkles. Highlights: a small white oval on the top left of every bubble. Soft pink shadows, never grey. Glitter as tiny random dots.

## Imagery
Gum bubbles, lollipops, cherries, lip gloss, rotary phones, milkshakes, kittens. Photos: high-key, pink-toned cut-outs.

## CSS
```css
:root {
  --bg: #FFE8F1; --surface: #FFFFFF; --text: #6B0F3A;
  --primary: #C4125F; --on-primary: #FFFFFF; --secondary: #FF8DBD; --accent: #B9F0DC;
  --font-display: "Chango", "Arial Rounded MT Bold", "Cooper Black", sans-serif;
  --font-body: "Nunito", "Arial Rounded MT Bold", Verdana, sans-serif;
  --radius: 32px; --border: 4px solid #FFFFFF; --shadow: 0 10px 24px rgba(196,18,95,.25);
}
.bubble { border-radius: 50%; background: radial-gradient(circle at 32% 26%, #FFF 0 7%, transparent 8%), radial-gradient(circle at 40% 35%, #FFC4DD, #FF8DBD 55%, #EC5E9C); box-shadow: var(--shadow); }
.scallop { background: radial-gradient(circle at 50% 0, var(--secondary) 70%, transparent 72%) 0 0/40px 24px repeat-x; height: 24px; }
.puffy { color: var(--secondary); text-shadow: 0 2px 0 #FFF, 0 6px 0 var(--primary), 0 12px 18px rgba(196,18,95,.35); }
```

## Do and don't
- Do limit the palette to pink plus two candy colours.
- Do add one grown-up glamorous element so it isn't a nursery.
- Don't use primary red, blue and yellow; that is Kidcore.
- Don't use black outlines everywhere.

## Accessibility
Deep berry on marshmallow passes. White on bubblegum pink fails: use berry text there. White is fine on cherry.

## Tell it apart
- Kidcore is primary-coloured toys and chaos.
- Pop Art has dots and black lines.
- Y2K is icy, metallic and technical.
