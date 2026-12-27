# Steampunk

Also asked for as: Victorian sci-fi, brass and gears, airship style, clockwork.

An alternative Victorian age that runs on steam. Machines are ornate, and ornament is mechanical.

## Signature
1. Gears, gauges, rivets, pipes and pocket watches.
2. Brass and copper on dark leather, navy or sepia paper.
3. Engraved illustration with fine hatching.
4. Playbill lettering: slab, spurred and shadowed faces stacked in ribbons.

## Use it for
Good for: escape rooms, tabletop games, gin and coffee, fairs, fantasy books, craft workshops.
Avoid for: modern software, clinical, minimal brands.

## Colours
| Role | Hex | Share |
|---|---|---|
| Ink navy | `#14263A` | 45% |
| Old paper | `#E9D3A6` | 25% |
| Brass | `#C08A3E` | 18% |
| Copper | `#9A4F2C` | 7% |
| Plum brown | `#3A2024` | 5% |

## Typography
- Display: Rye, Sancreek, Smokum or Ewert; fallback `"Rockwell Extra Bold", "Playbill", Georgia, serif`. Change face, size or width on each line.
- Body: Old Standard TT or IM Fell English, 18px.
- Set titles on arches and ribbons; add a drop line shadow.

## Layout
Symmetrical like a patent certificate or theatre bill. Heavy decorative frame, machine in the middle, title in ribbons, facts between small ornaments. Dense but ordered.

## Shapes and effects
Toothed wheels at several sizes that visibly mesh, rivets along edges, filigree corners, dials with needles. Metal by warm gradients with a dark line, or pure one-colour engraving. Gentle rotation if animated.

## Imagery
Airships, goggles, top hats, submarines, keys, lamps, mechanical animals. Draw in one ink with hatching lines.

## CSS
```css
:root {
  --bg: #14263A; --surface: #E9D3A6; --text: #E9D3A6;
  --primary: #C08A3E; --on-primary: #14100C; --secondary: #9A4F2C; --accent: #C08A3E;
  --font-display: "Rye", "Rockwell Extra Bold", Rockwell, Georgia, serif;
  --font-body: "Old Standard TT", "Book Antiqua", Georgia, serif;
  --radius: 6px; --border: 3px double #C08A3E; --shadow: 0 6px 14px rgba(0,0,0,.5);
}
.paper { background: var(--surface); color: #3A2024; }
.brass { background: linear-gradient(160deg, #F1CF8B, #C08A3E 35%, #7A4F1D 55%, #D9A85A 80%); color: var(--on-primary); }
.rivets { background: radial-gradient(circle at 40% 35%, #F1CF8B 0 14%, #7A4F1D 30% 34%, transparent 36%) 0 0/36px 36px repeat-x; height: 36px; }
/* Gear: <circle r="38" fill="none" stroke="#C08A3E" stroke-width="14"/><circle r="48" fill="none" stroke="#C08A3E" stroke-width="12" stroke-dasharray="15.08 15.08"/> */
```

## Do and don't
- Do make machines look as if they work: gears touch, pipes lead somewhere.
- Do vary lettering by line, as printers did.
- Don't glue random gears on everything.
- Don't use neon, chrome or clean sans type.

## Accessibility
Paper on navy passes, plum on paper passes. Brass on navy is for large text. Ornamented titles need plain text nearby.

## Tell it apart
- Art Deco has gold too, but smooth and streamlined.
- Gothic is religious, thorny and dark, without machines.
- Skeuomorphism copies real devices without a story.
