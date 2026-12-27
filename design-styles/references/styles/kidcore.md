# Kidcore

Also asked for as: 90s kid aesthetic, toy box style, childhood nostalgia, cartoon colours.

The overexcited happiness of a 1990s childhood: toys, stickers, cereal boxes and Saturday cartoons.

## Signature
1. Full-strength red, blue, yellow and green, often a rainbow.
2. Chunky plastic letters in changing colours.
3. Toys, blocks, stickers, stars and smiling objects.
4. Cheerful overload with rounded shapes.

## Use it for
Good for: snacks, toys, streetwear, parties, stickers, nostalgic campaigns, kids' events.
Avoid for: luxury, grief, formal, calm reading.

## Colours
| Role | Hex | Share |
|---|---|---|
| Sky | `#5CC8FF` | 30% |
| Red | `#F0282D` | 20% |
| Yellow | `#FFDD00` | 20% |
| Blue | `#1546D8` | 15% |
| Green | `#2DB84B` | 15% |

## Typography
- Display: Titan One, Chango, Fredoka 700 or Bagel Fat One; fallback `"Comic Sans MS", "Arial Rounded MT Bold", sans-serif`. Every letter a different colour, small tilts, thick white or dark outline.
- Body: Fredoka or Baloo 2, 500, 17 to 18px.

## Layout
Sticker sheet or cereal box: title on top, mascot in the middle, bursts and badges around. Everything large. Rainbow or road leads through the page.

## Shapes and effects
Blocks, balls, bursts, clouds, rainbows, zigzag grass. Simple plastic shine, thick outlines, hard small shadows. Rounded corners everywhere.

## Imagery
Building blocks, crayons, teddy bears, yo-yos, robots, juice, dinosaurs with faces. Invent your own mascot; do not copy known characters or toy brands.

## CSS
```css
:root {
  --bg: #5CC8FF; --surface: #FFFFFF; --text: #14205A;
  --primary: #D91C22; --on-primary: #FFFFFF; --secondary: #1546D8; --accent: #FFDD00;
  --font-display: "Titan One", "Arial Rounded MT Bold", "Comic Sans MS", sans-serif;
  --font-body: "Fredoka", "Arial Rounded MT Bold", Verdana, sans-serif;
  --radius: 28px; --border: 6px solid #14205A; --shadow: 0 8px 0 #14205A;
}
.toy span { display: inline-block; -webkit-text-stroke: 10px #FFF; paint-order: stroke fill; }
.toy span:nth-child(4n+1) { color: #F0282D; transform: rotate(-6deg); } .toy span:nth-child(4n+2) { color: #1546D8; transform: translateY(8px); }
.toy span:nth-child(4n+3) { color: #2DB84B; transform: rotate(5deg); } .toy span:nth-child(4n) { color: #FF8A00; transform: translateY(-6px); }
.rainbow { border-radius: 999px 999px 0 0; background: radial-gradient(circle at 50% 100%, transparent 40%, #1546D8 40% 48%, #2DB84B 48% 56%, #FFDD00 56% 64%, #F0282D 64% 71%, transparent 71%); }
```

## Do and don't
- Do give at least one object a happy face.
- Do rotate through the colours in the same order.
- Don't fade into pastel pink; that is Bubbleglam.
- Don't use crude scribbles; that is Naive.

## Accessibility
Navy on sky and white passes. Multi-colour letters need an outline. Yellow never carries white text. If the audience is children, keep words simple and targets big.

## Tell it apart
- Memphis is abstract pattern for adults.
- Pop Art is ironic advertising with dots.
- Naive looks drawn by a child; Kidcore looks made for a child.
