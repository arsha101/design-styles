# Web 1.0

Also asked for as: GeoCities, old web, 90s homepage, early internet.

The home-made web of the 1990s: anyone could publish, and did, with tiled backgrounds and default fonts.

## Signature
1. Tiled background (stars, clouds, pattern) behind centred text.
2. Default fonts in clashing colours: Times New Roman, Comic Sans, Courier.
3. Bevelled grey boxes, table borders and blue underlined links.
4. Badges, dividers, visitor counter, "under construction" signs and pixel pictures.

## Use it for
Good for: personal sites, fan pages, jokes, game jams, nostalgic campaigns.
Avoid for: trust-critical shops, health, professional portfolios without irony.

## Colours
Use the web-safe set at full strength: black `#000000`, yellow `#FFFF00`, cyan `#00FFFF`, lime `#00FF00`, magenta `#FF00FF`, red `#FF0000`, link blue `#0000EE`, visited purple `#551A8B`, grey `#C0C0C0`.
Background about 60% dark tile, 25% grey boxes, the rest is loud text.

## Typography
- Display and body: `"Times New Roman", Times, serif`; second voice `"Comic Sans MS", cursive`; code `"Courier New", monospace`. Web fonts are not needed; Comic Neue is a substitute where Comic Sans is missing.
- Sizes follow old HTML: 13, 16, 18, 24, 32, 48px. Bold, italic, centred, underlined.

## Layout
One centred column 600 to 760px wide built like nested tables with visible borders, sometimes a narrow menu on the left. Rainbow dividers separate sections. A message such as "Best viewed in 800x600" closes the page.

## Shapes and effects
`border: outset` and `inset`, ridge tables, hard pixels (`image-rendering: pixelated`), WordArt-like headings with a flat extrusion. No soft shadow, no rounded corners, no smooth gradients in panels.

## Imagery
Pixel icons 16 to 64px: globe, envelope, flame, planet, computer. Draw with a small pixel grid in SVG using `shape-rendering="crispEdges"`. Make your own 88x31 badges.

## CSS
```css
:root {
  --bg: #000000; --surface: #C0C0C0; --text: #FFFF00;
  --primary: #0000EE; --on-primary: #FFFFFF; --secondary: #FF00FF; --accent: #00FF00;
  --font-display: "Times New Roman", Times, serif;
  --font-body: "Comic Sans MS", "Comic Neue", cursive;
  --radius: 0; --border: 3px outset #DFDFDF; --shadow: none;
}
body { background: #000 radial-gradient(#FFF 1px, transparent 1.6px) 0 0/43px 43px; color: var(--text); text-align: center; }
.box { background: var(--surface); color: #000; border: var(--border); padding: 12px; }
.box a { color: #0000EE; text-decoration: underline; }
.rule { height: 4px; border: 0; background: linear-gradient(90deg, red, orange, yellow, lime, cyan, blue, magenta); }
.counter { font: 700 22px "Courier New", monospace; background: #000; color: #0F0; border: 3px inset #888; letter-spacing: .2em; }
```

## Do and don't
- Do write enthusiastic, personal copy.
- Do use real HTML controls with their default look.
- Don't smooth it into a modern layout with one old font.
- Don't use `<marquee>` or blinking for anything important.

## Accessibility
Yellow, lime and cyan on black pass; text in grey boxes is black. Prefer still pictures to flashing ones, never flash more than three times a second, and keep a working text link for every badge.

## Tell it apart
- Web 2.0 Gloss is smooth, rounded and professional.
- Vaporwave quotes old windows in pastel as art; Web 1.0 behaves like a real page.
- Neubrutalism is a clean modern layout with thick outlines.
