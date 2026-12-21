# Ekaterina Ryumina – Portfolio

One-page, mobile-first, responsive portfolio for a Brand / UX designer (course capstone, Idea 2).
Plain HTML and CSS: no build step, no JavaScript.

## Run / view

1. Open `index.html` in a browser, or run `python3 -m http.server 8000` in this folder and visit http://localhost:8000.
2. Keep `index.html`, `style.css`, `hero.jpeg` and the `.webp` card images in the same folder.
3. Internet is needed for the Google Fonts (Instrument Serif / Instrument Sans); without it the page uses Georgia and system-ui.
4. To test responsiveness: DevTools (F12) → device toolbar (Ctrl/Cmd + Shift + M), widths 360px → 1440px.
5. To test the dark theme: DevTools → Rendering → "Emulate CSS prefers-color-scheme: dark".

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Structure and content |
| `style.css` | All styles; comments explain each decision and its course week |
| `hero.jpeg` | Portrait |
| `*-400/800/1080.webp` | Card images in three widths for `srcset` |

## Breakpoints and why

Mobile-first: base CSS is the ~360px layout; each breakpoint only adds changes (`min-width`).
Values were found by widening the window until the content stopped fitting, not from device names.

| Breakpoint | Change | Reason |
| --- | --- | --- |
| `40rem` (640px) | Cards 1 → 2 columns; Competencies/Skills side by side; footer in one row | Two cards need about 17rem each plus gap and margins |
| `50rem` (800px) | "Menu" button replaced by the navigation links | Logo and links need about 48rem on one line |
| `64rem` (1024px) | 6-column grid: 2 large + 3 small cards | Three cards per row need about 18rem each |

The hero photo wraps under the text without a media query (wrapping flex row), and type and spacing scale with `clamp()`.

## Techniques

Flexbox (header, hero, footer, card content) · CSS Grid (cards, skills) · `clamp()` / `min()` / `rem` fluid sizing · `srcset` + `sizes` + `object-fit` + lazy loading · `<details>` menu · 44px touch targets with `pointer` / `hover` queries · `:focus-visible` · design tokens · dark theme with `light-dark()` and `prefers-color-scheme`.

## Known limitations

- "View case study" links use `href="#"` until the case-study pages exist.
- No contact form, only email and Telegram links.
- The wide-screen menu and the theme need recent browsers (`::details-content`, `light-dark()`: roughly 2024+).
