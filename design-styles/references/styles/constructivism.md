# Constructivism

Also asked for as: Soviet poster, Russian avant-garde, propaganda poster, agitprop.

A Russian avant-garde movement of the 1920s that treated design as a tool for society. Everything pushes, points or shouts.

## Signature
1. Strong diagonals: the whole composition leans, usually around 15 to 45 degrees.
2. Red, black and cream only.
3. Cut-out photo figures or hands mixed with flat wedges, beams and circles.
4. Blocky capitals that follow the diagonals or wrap a circle, set at several sizes.

## Use it for
Good for: calls to action, campaigns, sports, protests, product launches, music.
Avoid for: calm services, luxury, health advice, anything needing neutrality. Use it as a graphic language; leave out party symbols unless the subject is history.

## Colours
| Role | Hex | Share |
|---|---|---|
| Aged paper | `#EFE6D2` | 45% |
| Red | `#C8201A` | 30% |
| Black | `#171412` | 25% |
| Optional | `#C9A24B` ochre | tiny |

## Typography
- Display: Oswald, Anton or Russo One; fallback `Impact, "Arial Narrow", sans-serif`. Capitals, weight 700, line height 0.9.
- Body: Roboto Condensed or Barlow Condensed 500, 17px.
- Do not swap Latin letters for Cyrillic ones that merely look similar; it reads as a mistake to anyone who knows the alphabet.

## Layout
Pick one main diagonal and make type, beams and picture obey it, with a counter-diagonal for tension. Aim the diagonal at the message. Fill the page edge to edge. On web, tilt the hero only and keep reading text level.

## Shapes and effects
Wedges, thick beams, concentric rings, arrows, exclamation marks. Hard edges, flat ink. A little paper grain or misregistered ink helps. No gradients, no soft shadows, no rounded corners.

## Imagery
High-contrast black-and-white cut-outs seen from below or above: hands, tools, faces calling out, towers. Without photos, build a megaphone, hammer, wheel or tower from polygons.

## CSS
```css
:root {
  --bg: #EFE6D2; --surface: #F8F2E4; --text: #171412;
  --primary: #C8201A; --on-primary: #FFFFFF; --secondary: #171412; --accent: #C8201A;
  --font-display: "Oswald", Impact, "Arial Narrow", sans-serif;
  --font-body: "Barlow Condensed", "Arial Narrow", Arial, sans-serif;
  --radius: 0; --border: 8px solid #171412; --shadow: none;
}
.stage { position: relative; overflow: hidden; }
.beam { position: absolute; left: -10%; width: 120%; background: var(--primary); color: var(--on-primary); transform: rotate(-18deg); font: 700 72px/1.1 var(--font-display); text-transform: uppercase; }
.wedge { background: var(--text); clip-path: polygon(0 0, 100% 50%, 0 100%); }
.rings { border-radius: 50%; background: radial-gradient(circle, var(--primary) 0 28%, var(--text) 28% 56%, var(--primary) 56% 70%, transparent 70%); }
```

## Do and don't
- Do make the main diagonal unmistakable, at least a third of the page.
- Do let type act as a physical beam or block.
- Don't add blue, yellow and friendly shapes; that slides into Bauhaus.
- Don't tilt each element at a different random angle.

## Accessibility
White on red and black on paper both pass. Red on black does not; use cream text on black. Keep paragraphs horizontal.

## Tell it apart
- Bauhaus is balanced and level with three primaries.
- Punk is also red and black but torn, hand-made and disordered.
- Modernism is quieter and has no slogan.
