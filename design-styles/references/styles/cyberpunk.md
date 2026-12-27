# Cyberpunk

Also asked for as: neon dystopia, Blade Runner style, night city, high tech low life.

Advanced technology in a decaying city. It rains, the signs never switch off, and someone is watching.

## Signature
1. Night city with stacked neon signs and wet reflections.
2. Black base with magenta, cyan and a warning yellow.
3. Dense layers of interface: brackets, codes, warnings, scan lines.
4. Angular panels with cut corners and small damage.

## Use it for
Good for: games, security events, sci-fi, hackathons, electronic music, streaming.
Avoid for: families, wellness, trust-building public services.

## Colours
| Role | Hex | Share |
|---|---|---|
| Night | `#07090F` | 60% |
| Steel | `#16202E` | 15% |
| Magenta | `#FF2A6D` | 10% |
| Cyan | `#05D9E8` | 10% |
| Hazard yellow | `#F9F002` | 5% |

## Typography
- Display: Chakra Petch 700, Oxanium or Rubik Glitch (one word only); fallback `"Bahnschrift", "Arial Narrow", sans-serif`. Capitals, tight.
- Body: Share Tech Mono or IBM Plex Mono, 15 to 16px.
- Signs in other languages need correct, relevant words.

## Layout
Asymmetrical and layered: city or figure behind, panels in front, vertical sign on one side. Information crowds the edges while the message sits on a clear dark panel.

## Shapes and effects
Cut corners by `clip-path`, neon glow, rain streaks, scan lines, hazard stripes, brackets, barcode. One brief glitch on the title. Reflections: flipped, blurred light below.

## Imagery
Towers with lit windows, cables, hooded figures from behind, wedge cars, drones, market stalls under signs. Draw silhouettes in three depths with haze between.

## CSS
```css
:root {
  --bg: #07090F; --surface: #16202E; --text: #D7F9FF;
  --primary: #F9F002; --on-primary: #07090F; --secondary: #FF2A6D; --accent: #05D9E8;
  --font-display: "Chakra Petch", "Bahnschrift", "Arial Narrow", sans-serif;
  --font-body: "Share Tech Mono", Consolas, monospace;
  --radius: 0; --border: 1px solid #05D9E8; --shadow: 0 0 22px rgba(255,42,109,.55);
}
.panel { background: var(--surface); clip-path: polygon(0 0, calc(100% - 24px) 0, 100% 24px, 100% 100%, 24px 100%, 0 calc(100% - 24px)); padding: 24px; }
.neon { color: #FFE3EC; text-shadow: 0 0 4px #FFF, 0 0 14px var(--secondary), 0 0 42px var(--secondary); }
.scan { background: repeating-linear-gradient(0deg, rgba(5,217,232,.07) 0 1px, transparent 1px 4px); pointer-events: none; }
.hazard { background: repeating-linear-gradient(-45deg, var(--primary) 0 14px, var(--on-primary) 14px 28px); height: 14px; }
```

## Do and don't
- Do add dirt, rain and density; clean neon is something else.
- Do keep yellow for the most important action.
- Don't fill panels with nonsense code; write details that fit the subject.
- Don't glow everything equally.

## Accessibility
Pale cyan on night passes. Magenta text is for large sizes. Glitch and flicker need a reduced-motion version and must stay under three flashes a second.

## Tell it apart
- Synthwave is open road and sunset; Cyberpunk is crowded street and rain.
- Surveillance shows footage and tracking, not a neon city.
- Cyberpop is bright and cute.
