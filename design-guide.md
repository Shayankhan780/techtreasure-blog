# TechTreasure Blog: Design Guide

**Theme:** Cyberpunk neon

A dark, futuristic look with glowing neon colors, like a city at night.

## Color Palette

| Role | Color | Hex |
|------|-------|-----|
| Background | Midnight black | `#0a0a12` |
| Cards and panels | Deep navy | `#12121f` |
| Main accent | Neon cyan | `#00f0ff` |
| Second accent | Neon magenta | `#ff00e5` |
| Highlight (headings) | Electric yellow | `#fcee0a` |
| Body text | Soft white | `#e6e6f0` |
| Muted text | Grey violet | `#8888aa` |

Neon colors are used sparingly against the dark background so that text stays
easy to read.

## Typography

- **Font family:** Courier New, with monospace as the fallback, to give a
  terminal and hacker feel.
- **Main headings (h1):** large, neon cyan or magenta, with a glowing
  text shadow.
- **Section headings (h2, h3):** yellow or cyan, smaller and without glow.
- **Body text:** soft white, normal weight, line height 1.6 for comfortable
  reading.

## Layout Strategy

- A full-width header at the top with the site name and a glowing bottom border.
- A single centered content column, 800 px wide at most, so lines of text are
  not too long.
- Content is grouped into cards with a thin neon border and a soft glow.
- A simple footer at the bottom with the copyright line.
- The layout uses flexible widths, so it works on both desktop and mobile
  screens.
- A navigation bar at the top links the Home and Blog pages (added on the
  `feature-navbar` branch).
