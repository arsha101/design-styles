# 80's Editorial

Also asked for as: eighties magazine, 80s print, VHS cover, The Face style.

The high-energy magazine and packaging look of the 1980s: a firm grid that the designer keeps interrupting with colour, cut-outs and swagger.

## Signature
1. Magazine structure: masthead, issue line, columns, cover lines, barcode.
2. Duotone or halftone portrait in two loud colours, cut out over a flat field.
3. A band of stacked stripes, or one spray, brush or tape mark breaking the grid.
4. Mixed type: heavy condensed sans beside a slab or bold italic.

## Use it for
Good for: fashion, music, interviews, streetwear, podcasts, launch pages, retro packaging.
Avoid for: quiet reading apps, legal, medical.

## Colours
Loud set: cyan `#12A5D6`, pink `#F59AC6`, yellow `#FFE11A`, black `#111111`, white `#FFFFFF`.
Faded packaging set: cream `#E9D9BC`, orange `#E08A2C`, red `#C93A2E`, plum `#6A2440`.
Pick one set. In the loud set the background colour takes about 50%.

## Typography
- Display: Archivo Black or Anton for the masthead, Alfa Slab One or Bodoni Moda italic for contrast; fallback `"Arial Black", "Rockwell", serif`.
- Body: Archivo 400 to 500 in narrow justified or ragged columns, 15px, line height 1.4.
- Let the cut-out overlap the masthead.

## Layout
3 or 6 columns with visible page furniture: folios, rules, captions, initial capitals. Then break it in one place: a rotated headline, a picture bursting its box, a scrawl across a face.

## Shapes and effects
Halftone dots, flat stripes, thick rules, small triangles and grids as page furniture, spray paint. Slight ink misregistration. Avoid neon glow.

## Imagery
Attitude portraits, hard flash, sunglasses, cassettes, cameras. Without photos, use a duotone silhouette with halftone shading.

## CSS
```css
:root {
  --bg: #12A5D6; --surface: #FFFFFF; --text: #111111;
  --primary: #FFE11A; --on-primary: #111111; --secondary: #F59AC6; --accent: #C93A2E;
  --font-display: "Archivo Black", "Arial Black", Impact, sans-serif;
  --font-body: "Archivo", "Helvetica Neue", Arial, sans-serif;
  --radius: 0; --border: 2px solid #111111; --shadow: none;
}
.halftone { background: radial-gradient(circle, var(--text) 32%, transparent 34%) 0 0/9px 9px; }
.stripes { height: 90px; background: linear-gradient(#E08A2C 25%, #C93A2E 25% 50%, #9A2B3C 50% 75%, #6A2440 75%); }
.columns { columns: 3; column-gap: 20px; column-rule: 1px solid var(--text); font: 400 15px/1.4 var(--font-body); }
```

## Do and don't
- Do include believable cover lines and small print, written for the real subject.
- Do break the grid once, clearly.
- Don't add glowing grids and chrome; that is Synthwave.
- Don't use all loud colours in equal amounts.

## Accessibility
Black on cyan, pink and yellow passes. White on cyan fails for body text. Keep text off halftone areas or put it on a solid strip.

## Tell it apart
- New Wave dissolves the grid; 80's Editorial interrupts it.
- Pop Art copies comics and products; this copies magazines.
- Memphis is pattern and shape without editorial structure.
