# Post-Modernism

Also asked for as: postmodern design, pomo, eclectic 80s/90s design.

A late 20th century answer to modernist rules: quote every period at once, contradict yourself, and wink.

## Signature
1. Obvious mixing: a classical column beside a cartoon colour beside a tech font.
2. Several typefaces in one headline, with changes of size, weight, outline and box.
3. Irony or a visual joke about design itself.
4. A layered collage where hierarchy is a game, not a ladder.

## Use it for
Good for: museums, culture festivals, essays, record sleeves, exhibitions, playful brands.
Avoid for: emergencies, medical, users in a hurry.

## Colours
| Role | Hex | Share |
|---|---|---|
| Black or cream ground | `#141414` / `#F4EBDD` | 40% |
| Red | `#C5283D` | 15% |
| Sky | `#6BA6DE` | 15% |
| Yellow | `#F5CF31` | 15% |
| Green | `#5C9E3E` | 15% |

## Typography
- Mix three on purpose: Bodoni Moda (classical), Archivo Black (modern), Courier Prime or Space Mono (machine). Fallback `Didot, "Arial Black", "Courier New"`.
- Body: a calm serif such as Libre Baskerville, 16px, line height 1.5.
- Switch face within a word, box one letter, outline another, but keep the word readable.

## Layout
Start from a grid and then disobey it in visible ways: columns that shift, a title that wraps round a corner, one block upside down. Give the parts equal volume so the eye wanders.

## Shapes and effects
Columns, pediments, arches, stairs, checkerboards, marble, terrazzo, torn paper, cartoon shapes. Drop shadows used as a joke. Combine flat, textured and drawn elements.

## Imagery
Historical fragments used out of context, scaled wrongly and coloured wrongly. Draw a pediment and columns as simple SVG.

## CSS
```css
:root {
  --bg: #F4EBDD; --surface: #FFFFFF; --text: #141414;
  --primary: #C5283D; --on-primary: #FFFFFF; --secondary: #6BA6DE; --accent: #F5CF31;
  --font-display: "Bodoni Moda", Didot, "Times New Roman", serif;
  --font-body: "Libre Baskerville", Georgia, serif;
  --radius: 0; --border: 3px solid #141414; --shadow: 10px 10px 0 #6BA6DE;
}
.mix b { font-family: "Archivo Black", sans-serif; } .mix i { font-family: "Space Mono", monospace; font-style: normal; background: var(--accent); }
.mix u { text-decoration: none; color: transparent; -webkit-text-stroke: 2px var(--text); }
.column { background: repeating-linear-gradient(90deg, #E7D9C3 0 10px, #BCA98C 10px 14px); }
.check { background: repeating-conic-gradient(var(--text) 0 25%, transparent 0 50%) 0 0/40px 40px; }
```

## Do and don't
- Do make every quotation recognisable.
- Do have an idea behind the joke, linked to the subject.
- Don't produce random clutter; each clash should be chosen.
- Don't slice letters until unreadable; that is Deconstructivism.

## Accessibility
Keep the practical information in one plain block. Outlined letters need a thick stroke. Check every colour pairing, because they change constantly here.

## Tell it apart
- Memphis is one branch: pattern and laminate colour, no historical quotes.
- New Wave experiments with type and layers and is less ironic.
- Maximalism wants richness; Post-Modernism wants contradiction.
