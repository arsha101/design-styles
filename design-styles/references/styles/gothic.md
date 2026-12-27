# Gothic

Also asked for as: blackletter, dark medieval, Victorian gothic, dark academia (its darker side), vampire.

Dark and dramatic, from medieval manuscripts and cathedrals to Victorian mourning and modern metal bands.

## Signature
1. Blackletter or thorny pointed lettering.
2. Black, ash and burgundy.
3. Pointed arches, tracery, thorns, moons and candles.
4. Engraved detail in deep shadow, with one light source.

## Use it for
Good for: metal and darkwave music, tattoo, fantasy games, Halloween, dark beers, late-night literary events.
Avoid for: children, medical, cheerful retail.

## Colours
| Role | Hex | Share |
|---|---|---|
| Black | `#0B090A` | 62% |
| Bone | `#D9CDB8` | 18% |
| Burgundy | `#7A1022` | 14% |
| Ash | `#6E6965` | 6% |

## Typography
- Display: Pirata One (sharp and bold, good for short titles), UnifrakturMaguntia (older and more ornate, good for names) or Grenze Gotisch (easiest to read); fallback `"Old English Text MT", "Blackadder ITC", serif`. Upper and lower case: all-capital blackletter is unreadable.
- Body: EB Garamond, IM Fell English or Cormorant, 18px, line height 1.55.
- One large ornamental initial does a lot of work.

## Layout
Vertical and symmetrical, like a church window or title page. Picture within a pointed arch, title above, text in a narrow column. Borders of thorns or fine lines, darker at the corners.

## Shapes and effects
Lancet arches, rose windows, quatrefoils, spikes, chains, crosses only if they suit the subject. Fine engraving lines, vignette, fog. No glow except candle or moon.

## Imagery
Ravens, roses, moths, hooded figures, ruins, bare branches, candles, keys. Draw with bone lines on black, shaded by hatching.

## CSS
```css
:root {
  --bg: #0B090A; --surface: #1A1416; --text: #D9CDB8;
  --primary: #7A1022; --on-primary: #F2E9DA; --secondary: #9A938C; --accent: #D9CDB8;
  --font-display: "Pirata One", "Old English Text MT", serif;
  --font-body: "EB Garamond", Garamond, Georgia, serif;
  --radius: 0; --border: 1px solid #D9CDB8; --shadow: inset 0 0 120px #000;
}
/* pointed arch, works at any size */
.lancet { width: 40%; aspect-ratio: 5 / 7; background: linear-gradient(#3A0A14, #0B090A); mask: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 140' preserveAspectRatio='none'%3E%3Cpath d='M0 140V66Q0 24 50 0Q100 24 100 66V140Z'/%3E%3C/svg%3E") center / 100% 100% no-repeat; }
.initial::first-letter { font: 400 5em/.7 var(--font-display); float: left; padding: .06em .1em 0 0; color: #C8324A; } /* lighter burgundy, only for a large initial on black */
.vignette { background: radial-gradient(ellipse at 50% 40%, #2A1B1E, var(--bg) 70%); }
```

## Do and don't
- Do set titles short; blackletter tires quickly.
- Do keep one strong light and lose the rest in shadow.
- Don't use a generic serif in gold on brown; without points and thorns it is only "vintage".
- Don't turn it into cartoon horror with dripping blood.

## Accessibility
Bone on black passes. Burgundy on black fails as text: use it for areas with bone text on top. Repeat blackletter titles in plain type nearby.

## Tell it apart
- Art Nouveau curves softly and is light; Gothic is pointed and dark.
- Steampunk has brass machines and warm sepia.
- Grunge is dirty and modern.
