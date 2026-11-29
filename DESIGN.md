# Mutaz Haroun portfolio: design system

Direction: a clean, light, editorial portfolio that leads with proof. Structure and feel follow the
Behance reference Mutaz chose (floating pill nav, centred wide-grotesk hero with a cut-out portrait,
a grey "highlights" band, big rounded project cards with a stat bar, a 2x2 grid, a contact form).
The colours of the project cards come from the Kigali mural behind him, so the page keeps a quiet
link to his identity without the loud "painted wall" look of version one.

Single light theme, no dark mode (the reference has none).

## Color

| Token | Value | Role |
|---|---|---|
| `--paper` | `#FFFFFF` | Hero, cards on the grey band, form fields |
| `--mist` | `#F3F3F1` | Highlights band and contact band backgrounds |
| `--ink` | `#111114` | Headings, body text, primary buttons |
| `--ink-soft` | `#55555E` | Secondary text, captions (7.4:1 on white, 6.7:1 on mist) |
| `--line` | `#E3E3E0` | Hairlines and input borders only |
| `--focus` | `#2F4FB0` | Focus rings and inline links |
| `--leaf` / `--leaf-ink` | `#E3ECD9` / `#1E3A17` | E&J Bloomtech card (gardening) |
| `--brick` / `--on-brick` | `#B8431C` / `#FFFFFF` | Ijisho Art Space card (5.0:1) |
| `--cobalt` / `--on-cobalt` | `#2F4FB0` / `#FFFFFF` | SheifaCare card (7.1:1) |
| `--sand` / `--sand-ink` | `#EFE4D2` / `#2A2466` | Word Learner card |
| `--gold` | `#F2B33D` | Small accents only: the "now" dot, KUSH card ground with `--ink` text |

One primary action colour: black pills. No gradients anywhere.

## Typography

- Display: **Archivo**, width 125 (expanded), weight 800. Headings and card titles only.
- Body and UI: **Manrope** 400 / 500 / 700.
- Arabic: **Reem Kufi** 600, only for his name and the small Arabic section marks.

| Step | Size / line height | Use |
|---|---|---|
| Display XL | clamp(44px, 7vw, 88px) / 1.0 | Hero headline |
| Display L | clamp(36px, 5vw, 60px) / 1.04 | Featured project title |
| Display M | clamp(28px, 3.4vw, 40px) / 1.08 | Section titles, grid card titles |
| Title | 20px / 1.25, Archivo 800 | Highlight item titles |
| Body L | 19px / 1.55 | Hero subline, lead paragraphs |
| Body | 16px / 1.6 | Everything else |
| Small | 14px / 1.45 | Captions, stat labels, nav |

Headings `text-wrap: balance`, body `text-wrap: pretty`, antialiased.

## Spacing and layout

8px scale: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128.
Content width 1120px, side gutter 24px (16px under 400px).
Sections: 96px vertical on desktop, 64px under 760px.
Hero, section titles and project-card copy are centred, as in the reference; highlight items and
form are left-aligned inside their grid.

## Shape and depth

Radius: card 32px, inner media 20px (32 - 12 padding), stat bar 999px, buttons 999px, inputs 14px.
Shadows: one only, for the floating nav and stat bars:
`0 1px 2px rgba(17,17,20,.06), 0 8px 28px rgba(17,17,20,.08)`.
Screenshots get a 1px `rgba(17,17,20,.08)` outline.

## Components

- **Nav**: floating white pill, centred, sticky 16px from the top. Links 14px, 44px tall hit areas.
- **Buttons**: primary = ink pill, white text, 48px tall; secondary = white pill with ink text.
  Hover darkens/raises shadow, press scales to .97, focus = 3px `--focus` ring with 3px offset.
- **Highlight item**: 40px line icon, Archivo title, 2-line description, optional "See more ↗" link.
- **Project card**: rounded coloured panel, centred eyebrow (project name), Display title, one
  paragraph, real screenshot in a device frame, then a white stat bar: app mark + name, two facts,
  black CTA pill.
- **Grid card**: same panel at half width, title, one line, CTA pill, screenshot below.
- **Input**: white, 1px `--line`, 14px radius, 48px tall, label above.

## Imagery and icons

- Portrait: Mutaz cut out from the mural photo, greyscale, sitting on the hero's bottom edge.
- Project images: real screenshots taken from the live site and from his repos, never mockups.
- Icons: one stroke set (1.75px, round caps), drawn inline as SVG. No emoji.

## Motion

One page-load sequence on the hero (headline, subline, portrait staggered 100ms).
Interactive transitions on transform, box-shadow, background-color only. All motion off under
`prefers-reduced-motion`.
