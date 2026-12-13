# MetroCommons — Accessible Community News & Civic Portal (Yuva Week 3)

MetroCommons is a responsive, dependency-free community news and municipal information portal built with semantic HTML, modern CSS, and vanilla JavaScript to demonstrate practical web accessibility and usability best practices.

## Project Structure

```text
yuva-week-3-accessibility/
├── index.html                  # Semantic portal markup (landmarks, search, table, form, native <dialog>)
├── css/
│   └── styles.css              # High-contrast tokens, :focus-visible rings, responsive reflow, reduced motion
├── js/
│   └── app.js                  # Accessible filtering, live status updates, dialog focus management, validation
├── assets/
│   └── images/                 # 8 local SVG editorial illustrations
├── audit/
│   └── check_accessibility.py  # Repeatable Python stdlib HTML/CSS/WCAG contrast audit script
├── README.md                   # Setup, usage, and testing instructions
└── REPORT.md                   # Full audit findings, improvements, WCAG alignment, and limitations
```

## Quick Start

### Option 1: Serve with Python (Recommended)
```bash
cd yuva-week-3-accessibility
python -m http.server 8080
```
Open `http://localhost:8080` in your browser.

### Option 2: Open Directly
You can also open `index.html` directly in any modern browser; all stylesheets, scripts, and SVG illustrations are self-contained locally with zero external network dependencies.

## Features & Accessibility Highlights

- **Skip Navigation & Landmarks:** Includes a keyboard-visible `"Skip to main content"` link and semantic `<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`, and `<form role="search">` regions.
- **Keyboard Navigation & Focus Management:**
  - `Tab` / `Shift+Tab` moves sequentially through all controls with a high-contrast `3 px` `:focus-visible` outline.
  - Opening any article card launches a native `<dialog>` reader (`showModal()`), places focus on the Close button, closes on `Escape`, and restores focus to the triggering card button.
  - The responsive mobile navigation menu updates `aria-expanded`, closes on `Escape`, and returns focus to the Menu button.
- **Live Search, Topic Filters & Saved Articles:**
  - Filter dispatches by keyword, topic (`aria-pressed`), saved state, or sort order.
  - Screen-reader-friendly status messages (`role="status"`, `aria-live="polite"`) announce updated result counts dynamically.
- **Accessible Hearings Table & Newsletter Form:**
  - Municipal schedule table uses `<caption>` and `<th scope="col|row">` headers.
  - Newsletter validation displays a focused `role="alert"` error summary with jump links, inline `aria-invalid="true"` error messages, and a polite confirmation notice.
- **Visual Comfort & Responsive Reflow:**
  - Verified contrast ratios (`>= 5.91:1` for checked text/button pairs) and non-color indicators (text labels, borders, checkmarks).
  - Supports narrow `320 px` screens and browser zoom without horizontal page overflow, respects `@media (prefers-reduced-motion: reduce)`, and includes `@media (forced-colors: active)` borders.

## Running the Accessibility Audit Script

Run the built-in Python audit script (requires Python 3.10+, zero external packages):

```bash
python audit/check_accessibility.py
```

This checks document language, title, skip link, landmarks, heading hierarchy, form labels, button/link names, image `alt` attributes, table headers, `:focus-visible` and `prefers-reduced-motion` CSS rules, live regions, and WCAG 2.1 contrast ratios.

See [REPORT.md](REPORT.md) for the complete baseline-to-final audit log, WCAG 2.1 mapping, and environment limitations.
