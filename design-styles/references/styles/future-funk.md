# Future Funk

Also asked for as: anime disco, city pop poster, Japanese retro groove.

A music-born style that takes vaporwave, speeds it up and adds disco and 1980s anime. Pure weekend energy.

## Signature
1. Hot saturated pink, violet, cyan and yellow, edge to edge.
2. Slanted, striped, glossy lettering with outlines.
3. Japanese text used as a graphic partner to the title.
4. Anime-style character or city night with sparkles and moving patterns.

## Use it for
Good for: dance music, parties, arcades, drinks, streaming, game nights, summer drops.
Avoid for: calm services, legal, luxury.

## Colours
| Role | Hex | Share |
|---|---|---|
| Ultraviolet | `#3D12A8` | 35% |
| Hot pink | `#FF3FA0` | 25% |
| Cyan | `#22E0F0` | 15% |
| Yellow | `#FFE53B` | 15% |
| White | `#FFFFFF` | 10% |

## Typography
- Display: Racing Sans One, Righteous or Dela Gothic One, slanted -8 degrees with horizontal stripes; fallback `"Arial Black", Impact, sans-serif`.
- Japanese: Dela Gothic One, RocknRoll One or DotGothic16. Use a true translation or a relevant word, checked before publishing.
- Body: M PLUS Rounded 1c 700, 16px.

## Layout
Diagonal movement. Title crosses the page, character or object bursts from the centre, stripes and dots fill the back. Vertical Japanese text along one side. Record-sleeve frame is optional.

## Shapes and effects
Speed stripes, checkerboard, sparkles, network lines, halftone, pixel brick or neon sign, equalizer bars. Glossy highlights and thick double outlines. Pattern may pulse with music.

## Imagery
Original anime-like characters with headphones, records, city windows, trains, drinks, cats. Do not copy existing characters.

## CSS
```css
:root {
  --bg: #3D12A8; --surface: #1F0763; --text: #FFFFFF;
  --primary: #FFE53B; --on-primary: #1F0763; --secondary: #FF3FA0; --accent: #22E0F0;
  --font-display: "Racing Sans One", "Arial Black", Impact, sans-serif;
  --font-body: "M PLUS Rounded 1c", "Arial Rounded MT Bold", Verdana, sans-serif;
  --radius: 999px; --border: 4px solid #FFFFFF; --shadow: 6px 6px 0 #FF3FA0;
}
.funk { display: inline-block; transform: skew(-10deg) rotate(-5deg); background: repeating-linear-gradient(0deg, var(--primary) 0 9px, var(--secondary) 9px 13px); -webkit-background-clip: text; background-clip: text; color: transparent; filter: drop-shadow(0 0 0 #FFF) drop-shadow(3px 3px 0 #FFF) drop-shadow(5px 5px 0 var(--surface)); }
.speed { background: repeating-linear-gradient(-55deg, var(--secondary) 0 26px, var(--bg) 26px 52px, var(--accent) 52px 60px); }
.eq { display: flex; gap: 6px; align-items: end; } .eq i { width: 16px; background: linear-gradient(var(--primary), var(--secondary)); }
```

## Do and don't
- Do make it feel like it is dancing.
- Do pair Japanese and Latin text as equals.
- Don't mute the colours into pastel.
- Don't write random characters for decoration.

## Accessibility
White on ultraviolet and dark violet on yellow pass. White on hot pink is for large text only. Pulsing patterns must stop with reduced motion.

## Tell it apart
- Vaporwave is slow and pastel; Future Funk is fast and saturated.
- Synthwave is dark roads; Future Funk is a bright dance floor.
- Italo Disco is airbrushed and European, without anime.
