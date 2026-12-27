# Web 2.0 Gloss

Also asked for as: Web 2.0, glossy button era, Frutiger Aero, Aqua style, mid-2000s startup.

The friendly shine of the mid-2000s web, when buttons looked like wet sweets and every logo had a reflection.

## Signature
1. Buttons and icons split into a lighter top half and darker bottom half.
2. Mirror reflections under objects.
3. Rounded corners, star badges ("Beta!", "New!") and soft drop shadows.
4. Sky blue and leaf green, with water, bubbles and grass.

## Use it for
Good for: nostalgic tech, eco apps, games, widgets, playful onboarding, media players.
Avoid for: current minimal brands, luxury, dark cinema.

## Colours
| Role | Hex | Share |
|---|---|---|
| White | `#FFFFFF` | 40% |
| Sky | `#2E9BE6` | 25% |
| Leaf | `#6CBF2B` | 18% |
| Pale sky | `#DFF3FF` | 12% |
| Orange badge | `#FF8A00` | 5% |

## Typography
- Display: Varela Round, Nunito 800 or M PLUS Rounded 1c; fallback `"Arial Rounded MT Bold", "Trebuchet MS", sans-serif`. Lowercase logo, two-colour words.
- Body: `"Lucida Grande", "Segoe UI", Verdana, sans-serif`, 14 to 16px, dark slate.

## Layout
Centred page about 960px wide on a light gradient. Big hero with headline on the left and shiny object on the right, one giant button, then three equal boxes with icons. Tabs across the top.

## Shapes and effects
Gloss: white-to-transparent ellipse over the top half. Reflection: a flipped copy fading out. Inner 1px white highlight, darker 1px border, soft shadow. Diagonal stripe backgrounds and bokeh circles.

## Imagery
Glassy icons, globes, water drops, leaves, clouds, butterflies, screens. Everything clean, wet and sunlit.

## CSS
```css
:root {
  --bg: #DFF3FF; --surface: #FFFFFF; --text: #1F3A4D;
  --primary: #14699F; --on-primary: #FFFFFF; --secondary: #6CBF2B; --accent: #FF8A00;
  --font-display: "Varela Round", "Arial Rounded MT Bold", "Trebuchet MS", sans-serif;
  --font-body: "Lucida Grande", "Segoe UI", Verdana, sans-serif;
  --radius: 14px; --border: 1px solid #0F5480; --shadow: 0 4px 10px rgba(0,50,90,.3);
}
.gloss { color: var(--on-primary); border: var(--border); border-radius: var(--radius); background: linear-gradient(#4E9FD0 0, #2B80B5 49%, #14699F 50%, #1B79B5 100%); box-shadow: var(--shadow), inset 0 1px 0 rgba(255,255,255,.7); text-shadow: 0 -1px 1px rgba(0,30,60,.7); }
.reflect { -webkit-box-reflect: below 2px linear-gradient(transparent 55%, rgba(255,255,255,.35)); }
.badge { background: var(--accent); color: #1F1300; clip-path: polygon(50% 0, 61% 12%, 77% 7%, 81% 23%, 97% 28%, 91% 44%, 100% 58%, 86% 67%, 86% 84%, 69% 84%, 58% 98%, 45% 88%, 29% 95%, 23% 80%, 6% 77%, 11% 60%, 0 48%, 13% 37%, 10% 20%, 27% 20%, 35% 5%); }
```

## Do and don't
- Do keep the gloss line at exactly half height on all controls.
- Do keep the light coming from above.
- Don't use neon, chrome liquid or pixel stars.
- Don't rely on `box-reflect` alone; it is missing in some browsers, so draw a flipped copy when it matters.

## Accessibility
Gloss lightens the top of a button, so check white text against the lightest part. Use dark text on orange and green.

## Tell it apart
- Y2K is stranger and more metallic, with gadgets and stars.
- Skeuomorphism copies real materials; this only copies shine.
- Glassmorphism is flat and frosted, not wet.
