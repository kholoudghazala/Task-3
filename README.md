# CSS Mastery Challenge (Part 1): Brew & Byte Tech Café

A multi-section landing page for **Brew & Byte**, a specialty coffee shop and coworking space for developers.
Built with pure foundational CSS (Lessons #01 to #16): no Flexbox, no Grid, no `position`, no frameworks.

## Project Structure

```
css-brew-and-byte-challenge/
├── index.html
├── css/
│   └── style.css
├── assets/
│   └── images/
│       ├── hero.svg
│       └── workspace.svg
├── screenshot-before.png
├── screenshot-after.png
└── README.md
```

## Before / After

| Before (HTML only) | After (with CSS) |
| --- | --- |
| ![Before](screenshot-before.png) | ![After](screenshot-after.png) |

> Take the screenshots yourself: open `index.html` once with the stylesheet link removed (before), and once normally (after).

## Where Each CSS Property Is Used

| Lesson | Property | Where it is used |
| --- | --- | --- |
| #01-#03 | External CSS | `<link rel="stylesheet" href="css/style.css">` in `<head>`, no inline styles |
| #04 | Naming conventions | `hero-section`, `menu-card`, `nav-link`, `rules-box`, `footer-section` |
| #05-#06 | `background-color` | `body`, header, footer, hero fallback color |
| #05-#06 | `background-image`, `no-repeat`, `center`, `cover` | `.hero-section`, `.workspace-section` |
| #06 | `background-attachment: fixed` | `.workspace-section` |
| #07 | `padding` (shorthand + individual) | `.navbar a`, `.cta-button`, `.menu-card`, sections, `.section-title` (`padding-bottom`) |
| #08 | `margin` (shorthand, individual, `auto`) | `.container { margin: 0 auto }`, `.menu-card`, `.note` |
| #09 | `border` (width, style, color, sides) | `.menu-card` (solid), `.card-three` (dashed), `.note` and `.rules-box` (`border-left`) |
| #10 | `outline`, `outline-offset` | `.featured-card`, `.cta-button` |
| #11 | `display: inline-block` | `.navbar a`, `.menu-card`, `.cta-button`, `.badge` |
| #12 | `display: none` / `visibility: hidden` | `.promo-note` (gone, no space) vs `.badge-spacer` (invisible, keeps space) |
| #13 | Grouping selectors | `h1, h2, h3` and `.card-one, .card-two, .card-three, .card-four` |
| #14 | Nesting (descendant selectors) | `.navbar a`, `.menu-card p`, `.footer-section span` |
| #15 | `width`, `max-width`, `min-width`, `height`, `min-height` | `.container`, `.menu-card`, `.rules-box` |
| #16 | `overflow-y: auto`, `overflow-x: hidden` | `.rules-box` (fixed height, vertical scroll) |

## Bonus

- `width: fit-content` on `.section-title`, which has a bottom border.
- Percentage widths and `max-width` plus two `@media` queries keep the page readable on small screens.

## display: none vs visibility: hidden

- `display: none` removes the element completely. It takes no space.
- `visibility: hidden` hides it but keeps its space, leaving an empty gap.
