# Accessibility Audit & Improvement Report — MetroCommons

**Project:** Yuva Week 3 — Web Accessibility & Usability Improvement  
**Portal Concept:** **MetroCommons** — Harborview Community News & Civic Information Portal  
**Deliverables Root:** `yuva-week-3-accessibility/`

---

## 1. Chosen Page Concept & Scope

**MetroCommons** is a responsive community news blog and municipal information portal designed for residents of Harborview. Public information portals serve diverse audiences—including older adults, commuters, screen-reader users, keyboard-only navigators, people with low vision or color-vision deficiency, and mobile users on small screens—so accessibility directly determines whether residents can read transit notices, find public hearings, and subscribe to alerts.

The portal includes:
- A site header with brand identity, responsive navigation drawer, and a skip-to-main-content link.
- A service notice banner and main hero heading.
- An interactive dispatch browser with keyword search, clear action, topic filter pills, saved-article filtering, sort selector, and live result announcements.
- Eight realistic community news cards with local editorial SVG illustrations, status badges, publication dates, bookmarking, and an accessible `<dialog>` article reader.
- A municipal public hearings schedule table paired with an accommodations request aside.
- A weekly newsletter subscription form with accessible client-side validation and error summary.
- An accessibility statement section and structured site footer.

---

## 2. Audit Approach, Tools Used & Limitations

### Audit Workflow
1. **Baseline (V1):** Built an initial, visually plausible version of MetroCommons containing common real-world accessibility defects (suppressed focus outlines, low-contrast muted text and buttons, clickable `<div>` cards, placeholder-only inputs, missing `<html lang>`, skipped heading levels, color-only alert indicators, non-semantic table cells, missing `prefers-reduced-motion`, and unannounced dynamic search updates).
2. **V1 Audit:** Audited V1 using the project's repeatable static/contrast script (`audit/check_accessibility.py`) to measure contrast ratios and inspect HTML/CSS/JS patterns.
3. **Remediation (V2):** Refactored `index.html`, `css/styles.css`, and `js/app.js` to address all identified issues using native semantic HTML first and targeted ARIA only where native HTML needed state/live-region support.
4. **Live Browser & Responsive Verification (V2):** Served the updated portal over a local Python HTTP server (`http://127.0.0.1:8765`) and inspected it in a real Chromium WebView browser at `1280×800` (desktop), `375×812` (mobile), and `320×812` (narrow mobile reflow).
5. **Post-Fix Re-Verification:** Fixed a `320×812` horizontal overflow found during the initial browser test, then re-ran both the live browser inspection and `audit/check_accessibility.py` after the final code edit.

### Tools Actually Used
- **`audit/check_accessibility.py` (Python 3.13.7 standard library):** Automated parser and WCAG relative-luminance contrast calculator checking `<html lang>`, `<title>`, skip links, landmarks, heading hierarchy, form labels, button/link names, image `alt` attributes, table semantics, `:focus-visible`, `prefers-reduced-motion`, `aria-live` status regions, and exact color contrast ratios.
- **Live Chromium WebView Browser Inspection:** Verified HTTP `200` asset loading (0 console errors, 0 failed requests), rendered `<img>` dimensions and `alt` attributes, live keyboard interactions (`Tab`, `Enter`, `Escape`), focus movement and restoration, ARIA state changes (`aria-expanded`, `aria-pressed`, `aria-invalid`), and horizontal scroll/reflow across `1280×800`, `375×812`, and `320×812`.

### Environment Limitations (Honest Disclosure)
- **Lighthouse CLI and WAVE extension** were not installed in this environment, so no Lighthouse or WAVE numerical score is claimed or reported. Instructions for running Lighthouse in Chrome DevTools are provided in Section 6 so evaluators can run it locally if desired.
- **Native desktop/mobile screen readers** (such as NVDA, JAWS, VoiceOver, or TalkBack) were not executed in this environment. ARIA attributes, live regions, labels, and `<dialog>` semantics were verified via DOM inspection and keyboard testing, while real spoken output should be spot-checked manually with a screen reader.

---

## 3. Audit Findings

### 3.1 Initial Baseline (V1) Findings (`audit/check_accessibility.py`)
Running `audit/check_accessibility.py` against the V1 baseline produced **6 passed, 23 failed**:

| Category | Observed V1 Finding | Impact / Guideline |
| --- | --- | --- |
| Document language | Missing `lang` attribute on `<html>` | Screen readers cannot select the right speech synthesizer profile (WCAG 3.1.1). |
| Skip link | No skip-to-main-content link before navigation | Keyboard users must tab through header links on every visit (WCAG 2.4.1). |
| Heading hierarchy | Skipped `h1` → `h3` (`Latest Dispatches`) | Breaks structural outline navigation for assistive technology (WCAG 1.3.1). |
| Focus visibility | `*:focus { outline: none; }` with no `:focus-visible` replacement | Keyboard users lose track of where focus is located (WCAG 2.4.7). |
| Contrast ratios | `.hero-sub` `#8fa0b5` on `#f8fafc` = **2.55:1**; `.results-meta` `#94a3b8` on `#ffffff` = **2.56:1**; `.card-tag` `#60a5fa` on `#ffffff` = **2.54:1**; Submit button `#ffffff` on `#38bdf8` = **2.14:1**; Error text `#f87171` on `#f8fafc` = **2.64:1** (all below 4.5:1) | Low-vision and glare-affected users struggle to read labels, buttons, and error messages (WCAG 1.4.3). |
| Interactive cards | `<div class="card" onclick="openArticle(...)">` | Completely unreachable via `Tab` and silent to screen readers as a button (WCAG 2.1.1, 4.1.2). |
| Form labels | `#search-input`, `#sub-name`, `#sub-email` relied on `placeholder` only without `<label>` | Placeholder disappears on input and is unreliable as an accessible name (WCAG 1.3.1, 3.3.2, 4.1.2). |
| Icon-only & vague controls | `#menu-toggle` had no accessible name; `#clear-btn` and `#modal-close` used bare `×` without `aria-label`; footer link read `"Click here"` | Screen readers announce `"button"` or `"times"` without purpose; link lists lack context (WCAG 2.4.4, 4.1.2). |
| Images | Card 2 omitted `alt`; Card 2 data used `alt: "image"` | Screen readers read raw filenames or meaningless `"image"` (WCAG 1.1.1). |
| Data table | Hearings `<table>` lacked `<caption>` and used `<td>` instead of `<th scope="col">` / `<th scope="row">` | Table cell relationships are lost in screen-reader table navigation (WCAG 1.3.1). |
| Dynamic updates & motion | No `aria-live` / `role="status"` on search counts; no `@media (prefers-reduced-motion: reduce)` | Blind users miss live filtering feedback; motion-sensitive users still see transitions (WCAG 2.3.3, 4.1.3). |
| Modal & mobile menu | `<div class="modal">` had no focus trap, Escape close, or focus return; `#menu-toggle` lacked `aria-expanded` | Keyboard focus escaped behind the modal and mobile drawer state was unannounced (WCAG 2.1.2, 2.4.3, 4.1.2). |

### 3.2 Intermediate Browser Inspection Finding (V2 First Pass)
During live Chromium inspection of V2 at **`320×812`** (narrow mobile / 400% zoom equivalence):
- **Found:** Horizontal overflow of ~`42.4 px` (`h1` shifted horizontally when scrolled) because `#menu-toggle` extended past `304.8 px` content width and `.table-wrap` / `.services-aside` inside CSS Grid expanded to the table's minimum content width (`327.59 px`).
- **Fixed:** Applied `minmax(0, 1fr)` grid tracks, `min-width: 0` on grid/flex items, `overflow-wrap: anywhere` on `.services-aside`, `flex-wrap: wrap` header rules, and `@media (max-width: 24rem)` responsive tightening.
- **Re-verified:** Re-testing at `320×812`, `375×812`, and `1280×800` confirmed `0` overflowing elements and `0 px` horizontal page shift.

### 3.3 Final V2 Audit Results
- **`audit/check_accessibility.py` (run after final edit):** **11 passed, 0 failed**.
  - Verified contrast ratios:
    - Body text (`#0f172a` on `#ffffff`): **17.85:1**
    - Muted text (`#475569` on `#ffffff` / `#f8fafc`): **7.58:1** / **7.24:1**
    - Primary accent text (`#0c4a6e` on `#ffffff`): **9.46:1**
    - Header links (`#e0f2fe` on `#0f2942`): **12.92:1**
    - Primary button (`#ffffff` on `#0369a1`): **5.93:1**
    - Error text (`#b91c1c` on `#fef2f2`): **5.91:1**
    - Warning text (`#78350f` on `#fffbeb`): **8.75:1**
    - Success text (`#14532d` on `#f0fdf4`): **8.70:1**
    - Focus ring (`#0369a1` on `#ffffff`): **5.93:1** | Light focus ring (`#fde047` on `#0f2942`): **11.25:1**
- **Browser Inspection (desktop `1280×800` and mobile `375×812`, `320×812`):**
  - **Console errors:** `0`
  - **Asset loading:** All 8 article SVGs loaded (`200 OK`) with non-empty descriptive `alt` text.
  - **Keyboard & state checks:** Skip link focused and jumped to `<main>`; search/clear updated `#results-status` and returned focus to `#search-input`; topic filters toggled `aria-pressed`; `"Read article"` opened native `<dialog>` with focus on `#modal-close` and `Escape` restored focus to the triggering card button; empty newsletter submission focused `#form-error-summary`, set `aria-invalid="true"`, and showed inline `#email-error`; valid submission showed `#form-success`; mobile menu toggled `aria-expanded` and closed on `Escape`.
  - **Heading order:** 14 visible headings (`h1` → `h2` → `h3`) with zero skipped levels.

---

## 4. Improvements Made & How They Help People with Disabilities

1. **Skip Link & Semantic Landmarks (`<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`, `<form role="search">`):**
   - *Who it helps:* Keyboard-only users, switch users, and screen-reader users.
   - *Why:* Lets users bypass repetitive header links immediately and jump directly to main content or search landmarks.
2. **Logical Heading Hierarchy (`h1` → `h2` → `h3`) & Native `<article>` List (`<ul>`):**
   - *Who it helps:* Screen-reader users who navigate primarily by headings and lists.
   - *Why:* Eliminates skipped heading levels and announces how many articles are in the list.
3. **High-Contrast Color Palette & Non-Color Indicators:**
   - *Who it helps:* People with low vision, color blindness, or reading outdoors on mobile screens.
   - *Why:* Raises all text and button pairs well above `4.5:1` (`5.91:1`–`17.85:1`) and pairs color changes with text prefixes (`Service Notice:`), borders, checkmarks (`✓`), and underlines on active filter pills.
4. **Visible `:focus-visible` Outlines & `44×44 px` Minimum Touch Targets:**
   - *Who it helps:* Keyboard navigators, users with tremors or motor impairments, and mobile touch users.
   - *Why:* Ensures every link, pill, input, and button displays a `3 px` high-contrast focus ring and provides comfortable hit targets.
5. **Keyboard-Accessible Cards & Native `<dialog>` Article Reader:**
   - *Who it helps:* Keyboard, switch, and screen-reader users.
   - *Why:* Replaced clickable `<div>` elements with explicit `<button>` controls carrying unique `aria-label` descriptions (`Read full article: ...`). Using native `<dialog>.showModal()` prevents background tabbing, handles `Escape` automatically, and restores focus to the originating button on close.
6. **Accessible Forms, Error Summary & Live Regions (`role="status"`, `role="alert"`):**
   - *Who it helps:* Screen-reader users and people with cognitive or attention disabilities.
   - *Why:* Explicit `<label for="...">` elements, `aria-describedby` hints/errors, `aria-invalid="true"`, an error summary with jump links focused on invalid submit, and polite live updates keep users informed of dynamic changes.
7. **Descriptive Image `alt` Text & Decorative SVG Hiding (`aria-hidden="true"`):**
   - *Who it helps:* Blind and low-vision users using screen readers or text-only modes.
   - *Why:* Every editorial illustration describes the scene concisely, while purely decorative icons (alert triangle, menu bars, badge) are hidden from assistive technology.
8. **Accessible Data Table (`<caption>`, `<th scope="col">`, `<th scope="row">`):**
   - *Who it helps:* Screen-reader users navigating tabular schedules.
   - *Why:* Associates every hearing date and location cell with both its column header and board/office row header.
9. **Reflow (`320 px` / 400% Zoom), `prefers-reduced-motion`, and `forced-colors` Support:**
   - *Who it helps:* Users with magnification, vestibular disorders, or Windows High Contrast Mode.
   - *Why:* Eliminates horizontal scrolling down to `320 px` width, disables transitions/smooth scrolling when reduced motion is requested, and preserves borders under forced colors.

---

## 5. Alignment with WCAG 2.1 Principles & Success Criteria

Based on the automated checks and live browser testing performed (excluding unrun native screen-reader or Lighthouse/WAVE checks):

| WCAG Principle | Relevant Success Criteria | How MetroCommons Supports It (Verified Scope) |
| --- | --- | --- |
| **Perceivable** | **1.1.1 Non-text Content (A)** | Informative article SVGs have descriptive `alt` text; decorative icons use `aria-hidden="true"`. |
| | **1.3.1 Info and Relationships (A)** | Semantic landmarks, ordered `h1`–`h3` headings, explicit `<label for>`, `<fieldset>`/`<legend>`, and `<table>` with `<caption>` and `scope`. |
| | **1.4.1 Use of Color (A)** | Active pills show `✓` + underline; service alert uses icon + `"Service Notice:"` text; errors show inline text + summary. |
| | **1.4.3 Contrast (Minimum) (AA)** | Verified text contrast ratios from `5.91:1` to `17.85:1` across all checked UI pairs. |
| | **1.4.10 Reflow (AA)** | Verified zero page-level horizontal overflow at `320×812` and `375×812` in Chromium. |
| | **1.4.11 Non-text Contrast (AA)** | Input borders, button borders, and `3 px` focus rings exceed `3:1` (`5.93:1` / `11.25:1`). |
| **Operable** | **2.1.1 Keyboard (A)** | All controls (nav, search, filters, card buttons, dialog, form, mobile menu) operate with `Tab`, `Enter`, `Space`, and `Escape`. |
| | **2.1.2 No Keyboard Trap (A)** | Native `<dialog>` and mobile menu close cleanly with `Escape` or close buttons and never trap users unintentionally. |
| | **2.3.3 Animation from Interactions (AAA)** | `@media (prefers-reduced-motion: reduce)` disables transitions and smooth scrolling. |
| | **2.4.1 Bypass Blocks (A)** | Skip-to-content link jumps directly to `<main id="main-content">`. |
| | **2.4.2 Page Titled (A)** | Descriptive `<title>` identifies MetroCommons and its purpose. |
| | **2.4.3 Focus Order (A)** | Logical DOM tab order; dialog opening moves focus inside and closing restores focus to the trigger button. |
| | **2.4.4 Link Purpose (In Context) (A)** | All navigation and footer links use clear, descriptive phrases (zero `"Click here"` links). |
| | **2.4.6 Headings and Labels (AA)** | Clear, unique section headings and visible input labels. |
| | **2.4.7 Focus Visible (AA)** | Prominent `3 px` `:focus-visible` outline with `3 px` offset across all interactive elements. |
| **Understandable** | **3.1.1 Language of Page (A)** | `<html lang="en">` declared. |
| | **3.3.1 Error Identification (A)** | Invalid newsletter fields set `aria-invalid="true"`, display inline text, and list issues in `#form-error-summary`. |
| | **3.3.2 Labels or Instructions (A)** | Visible labels, required/optional tags, and format hint (`Example: resident@example.org`). |
| **Robust** | **4.1.2 Name, Role, Value (A)** | Native buttons, links, `<dialog>`, `<select>`, checkboxes, and ARIA states (`aria-expanded`, `aria-pressed`). |
| | **4.1.3 Status Messages (AA)** | `role="status"` / `aria-live="polite"` announces search/filter counts and form confirmation; `role="alert"` announces form errors. |

*Note on Conformance Claims:* Full formal WCAG 2.1 Level AA conformance requires additional human evaluation (such as manual testing with NVDA/VoiceOver/JAWS screen readers and cognitive readability review). The criteria above reflect only what was directly verified in source code, `audit/check_accessibility.py`, and Chromium browser testing.

---

## 6. How to Run the Project & Repeat the Checks

### 1. Run the Portal Locally
From inside `yuva-week-3-accessibility/`:
```bash
python -m http.server 8080
```
Then open `http://localhost:8080` in Chrome, Edge, or Firefox. (Avoid opening `index.html` purely via `file://` if testing browser storage consistently, though all assets are local and work offline.)

### 2. Repeat the Automated Static & Contrast Audit
```bash
python audit/check_accessibility.py
```
Expected exit code: `0` (`11 passed, 0 failed`).

### 3. Optional Local Browser Audits (Lighthouse / WAVE / Screen Reader)
- **Chrome DevTools Lighthouse:** Open `http://localhost:8080` in Google Chrome → Open DevTools (`F12`) → **Lighthouse** tab → Select **Accessibility** (Mobile and Desktop) → **Analyze page load**.
- **WAVE Evaluation Tool:** Install the WAVE browser extension and run it on the served page.
- **Manual Keyboard & Zoom Check:** Unplug or ignore your mouse, press `Tab` from the top of the page, test `Enter`/`Space`/`Escape` on filters, article dialogs, mobile menu, and newsletter validation, and zoom the browser to `200%` and `400%`.
