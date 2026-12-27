# Y2K

Also asked for as: 2000s aesthetic, millennium style, cyber cute, early 2000s tech.

The shiny optimism of roughly 1997 to 2004, when the future looked like translucent plastic, bubbles and mobile phones.

## Signature
1. Inflated, glossy, see-through objects in icy blue, silver and hot pink.
2. Iridescent metal and lens sparkles.
3. Gadget screens, pixel cursors and tiny interface labels as decoration.
4. Rounded techno lettering, often stretched wide.

## Use it for
Good for: fashion drops, beauty, music, phone apps, parties, nostalgic tech.
Avoid for: legal, heritage brands, sober reports.

## Colours
| Role | Hex | Share |
|---|---|---|
| Ice blue | `#BFE6FF` | 40% |
| Electric blue | `#1677F2` | 20% |
| Silver | `#C9D2DC` | 18% |
| Hot pink | `#FF3EA5` | 14% |
| Lime | `#B8F229` | 8% |

## Typography
- Display: Zen Dots, Michroma or Orbitron; fallback `"Eurostile", "Bank Gothic", Verdana, sans-serif`. Wide, rounded, 0 to 0.05em tracking.
- Pixel accent: Silkscreen for labels and counters.
- Body: Tahoma, Verdana or Chakra Petch, 15 to 16px.

## Layout
One floating hero object, close and slightly fish-eyed, on a bright sky or tech grid. Around it: capsule panels, badges, small readouts and stars. Busy at the edges, clear in the centre.

## Shapes and effects
Blobs, capsules, orbit rings, 4-point stars, starburst stickers, bubbles. Every surface has a white highlight on top and a coloured glow below. Thin blueprint lines behind.

## Imagery
Flip phones, music players, sunglasses, butterflies, robots, CDs, bubbles. Draw with stacked gradients and highlights; add an iridescent sweep of pink, lime and blue.

## CSS
```css
:root {
  --bg: #BFE6FF; --surface: #F3FAFF; --text: #0B2350;
  --primary: #0F5FCC; --on-primary: #FFFFFF; --secondary: #FF3EA5; --accent: #B8F229;
  --font-display: "Zen Dots", "Eurostile", Verdana, sans-serif;
  --font-body: "Chakra Petch", Tahoma, Verdana, sans-serif;
  --radius: 28px; --border: 2px solid #FFFFFF; --shadow: 0 14px 30px rgba(15,95,204,.35);
}
.capsule { border-radius: 999px; border: var(--border); background: linear-gradient(#FFFFFF 0, #D5EEFF 48%, #8FCBFF 50%, #CDEBFF); box-shadow: var(--shadow), inset 0 -6px 12px rgba(22,119,242,.35); }
.iridescent { background: linear-gradient(115deg, #C9D2DC, #FFC1E3 22%, #D8FFB0 42%, #A9E4FF 60%, #CDB8FF 80%, #C9D2DC); }
.star { width: 48px; aspect-ratio: 1; background: #FFF; clip-path: polygon(50% 0, 57% 43%, 100% 50%, 57% 57%, 50% 100%, 43% 57%, 0 50%, 43% 43%); }
```

## Do and don't
- Do make at least one object look like translucent plastic.
- Do add small functional-looking labels related to the subject.
- Don't go dark and pure chrome; that is Chromecore.
- Don't copy a phone maker's logo or product.

## Accessibility
Navy on ice blue passes. Hot pink and lime are for shapes or for dark text on top. Pixel type stays above 14px.

## Tell it apart
- Web 2.0 Gloss is tidier: reflections, rounded buttons, green nature and blue sky.
- Gen X Soft Club is the blurry, calm side of the same years.
- Cyberpop is pastel collage with 90s desktop windows.
