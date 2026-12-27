# Glassmorphism

Also asked for as: frosted glass UI, glass cards, translucent interface.

Panels of frosted glass floating over a vivid, blurred background.

## Signature
1. Semi-transparent panel with strong background blur.
2. Colourful background with clear shapes, so there is something to blur.
3. Thin bright border on the glass, stronger at the top left.
4. Two or three depth layers.

## Use it for
Good for: dashboards, weather and music apps, login cards, overlays, credit cards, app intros.
Avoid for: long text, weak devices, printing.

## Colours
| Role | Hex | Share |
|---|---|---|
| Deep base | `#1B1147` | 35% |
| Violet glow | `#7C3AED` | 20% |
| Coral glow | `#FF6B6B` | 15% |
| Aqua glow | `#22D3EE` | 10% |
| Glass | white at 12 to 22% | 20% |

## Typography
- Display and body: Plus Jakarta Sans or Outfit; fallback `"SF Pro Display", "Segoe UI", sans-serif`. Display 600, body 500, 16px.
- Text on glass is pure white or a very dark tint, never grey.

## Layout
One main card, centred or offset, with smaller cards overlapping it. Let at least one background blob cross a card's edge: the change from sharp to blurred is the effect. Radius 20 to 28px.

## Shapes and effects
`backdrop-filter: blur(20px) saturate(160%)`, 1px white border at 35%, soft large shadow, faint noise to suggest frost. Background: 2 to 4 gradient orbs or light trails.

## Imagery
Abstract light and gradients, simple line icons. Solid 3D-looking spheres behind the glass help show the blur.

## CSS
```css
:root {
  --bg: #1B1147; --surface: #3A2C78; --text: #FFFFFF;
  --primary: #FFFFFF; --on-primary: #1B1147; --secondary: #7C3AED; --accent: #22D3EE;
  --font-display: "Plus Jakarta Sans", "Segoe UI", "Helvetica Neue", sans-serif;
  --font-body: "Plus Jakarta Sans", "Segoe UI", "Helvetica Neue", sans-serif;
  --radius: 24px; --border: 1px solid rgba(255,255,255,.35); --shadow: 0 20px 50px rgba(10,5,40,.45);
}
.glass { background: linear-gradient(135deg, rgba(255,255,255,.24), rgba(255,255,255,.08)); -webkit-backdrop-filter: blur(20px) saturate(160%); backdrop-filter: blur(20px) saturate(160%); border: var(--border); border-radius: var(--radius); box-shadow: var(--shadow); }
@supports not (backdrop-filter: blur(1px)) { .glass { background: var(--surface); } }
.orb { position: absolute; border-radius: 50%; background: radial-gradient(circle at 35% 30%, #FFB199, #FF6B6B 50%, #B02A6B); }
```

## Do and don't
- Do place strong colour behind the glass.
- Do limit glass to one or two layers per screen.
- Don't use glass on a plain white or grey page.
- Don't nest glass inside glass inside glass.

## Accessibility
Contrast changes with the background. Test text against the lightest area behind the card, and add a darker tint under the text if needed. Respect `prefers-reduced-transparency` with a solid panel.

## Tell it apart
- Neumorphism is opaque and monochrome.
- Web 2.0 Gloss has wet highlights; glass here is matt and frosted.
- Cyberminimalism may glow too, but has no cards floating in colour.
