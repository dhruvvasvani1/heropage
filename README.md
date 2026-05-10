# Hero Section — Figma to Code

A pixel-perfect HTML/CSS build of a compliance platform landing page. Colors, spacing, and typography are taken straight from Figma Inspect — nothing guessed.

---

## Project structure

```
heropage/
├── index.html
├── css/
│   └── style.css
├── assets/
│   ├── hero-illustration.png
│   └── section2-illustration.png
└── README.md
```

---

## How to open

Double-click `index.html` to open in the browser. In VS Code, right-click → **Open with Live Server** for auto-reload.

---

## Colors

All stored as CSS variables so one change updates the whole page.

| Name | Hex | Used for |
|---|---|---|
| Primary blue | `#4356D6` | Buttons, active links, "Compliance" highlight, checkmarks |
| Dark navy | `#1B1B43` | Headings |
| Body text | `#656590` | Paragraphs |
| Nav text | `#282828` | Navbar links |
| Card bg | `#E2E2FF` | Icon circles, floating cards |
| Star gold | `#FFAB00` | Rating stars |
| Lavender | `#B7B7FF` | Decorative arrows |
| White | `#FFFFFF` | Navbar, hero, section 2 backgrounds |

---

## Sections

**Navbar** — Sticky, 72px tall, white. Logo left, six links center, blue "Contact Us" right. Collapses to hamburger below 1024px.

**Mobile Drawer** — Slides in from the left on hamburger tap. Has logo, close button, all six links with icons, and a full-width CTA pinned to the bottom.

**Hero** — Two columns on desktop: text + CTAs on the left, illustration with two floating cards on the right. On mobile the illustration moves below and buttons go full-width. The word "Compliance" in the heading is styled blue with a `<span class="highlight">`.

**Why Compliance Matters** — Two columns on desktop: heading + illustration left, description + three feature items right. Each feature has a 48×48 icon circle with `#E2E2FF` background.

---

## Responsive breakpoints

| Breakpoint | What changes |
|---|---|
| ≤ 1024px | Hamburger nav, reduced font sizes and gaps |
| ≤ 768px | Single column layout, buttons stack full-width |
| ≤ 480px | Fonts scale down further for small phones |

---

## Spacing

Everything follows the 8pt grid — all padding and gap values are multiples of 8.

---

## Tech notes

- Plain HTML and CSS, no frameworks or build tools
- No inline styles in the HTML
- SVG icons are inline so they inherit the parent `color`
- Hero illustration loads `eager`, everything else is `lazy`
- Font: Inter via Google Fonts

---

## Illustrations

The current images are AI-generated placeholders. To go truly pixel-perfect, export the Figma assets at **2x PNG** and drop them in `assets/` using the same filenames:

- `hero-illustration.png`
- `section2-illustration.png`
