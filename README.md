# Personal Portfolio Website – Swamiraj Ramesh Patil

A multi-page personal portfolio website built with pure HTML5 and CSS3 as part of my Thiranex web development internship (Task 1 & Task 2). The project combines clean semantic HTML5 structure and WCAG accessibility practices with a mobile-first responsive CSS3 architecture, CSS Grid, Flexbox, and a CSS-only light/dark theme switcher.

## Project Structure

```text
portfolio/
├── index.html
├── about.html
├── skills.html
├── projects.html
├── contact.html
├── css/
│   └── style.css
├── assets/
│   └── images/
│       ├── decorative-divider.svg
│       ├── formify-preview.jpg
│       └── student-workspace.jpg
└── README.md
```

## Setup and Usage

1. Download or clone the `portfolio` folder.
2. Open `index.html` directly in any modern web browser, or serve the folder using a local development server (such as the VS Code Live Server extension or `python -m http.server 8000`).
3. Use the navigation bar at the top of each page to move between **Home**, **About**, **Skills**, **Projects**, and **Contact**.
4. Use the **Dark Mode** switch in the header to toggle between light and dark themes (implemented using pure CSS without JavaScript).

## Task 1 – Semantic HTML5 & Accessibility

- `<header>` and `<footer>` for consistent page branding and closing information.
- `<nav>` for primary and footer navigation menus.
- `<main>` to wrap the primary content of each page.
- `<section>` and `<article>` for grouped topics and self-contained content cards.
- `<aside>` for supporting profile summaries, learning focus notes, and academic details.
- `<figure>` and `<figcaption>` for images with explanatory captions.
- `<address>` for student and college details.
- `<fieldset>` and `<legend>` in `contact.html` to group related form fields.
- `lang="en"` declared on every `<html>` element.
- Skip-to-main-content link at the top of every page for keyboard and screen-reader users.
- Visible `:focus-visible` outlines on links, buttons, toggles, and form inputs.
- `aria-current="page"` on the active navigation link and `aria-label` on navigation landmarks and header controls.
- Descriptive `alt` text for meaningful images and empty `alt=""` for decorative divider images.
- Explicit `<label>` elements, `aria-describedby` hints, and native HTML5 validation attributes (`required`, `minlength`, `maxlength`, `type="email"`) on the contact form.

## Task 2 – Advanced CSS3 & Responsive Architecture

- **Mobile-First Responsive Design**: Base styles target small mobile viewports first, with progressive enhancement at `min-width: 768px` (tablet) and `min-width: 1024px` (desktop), plus fluid typography using `clamp()`.
- **CSS Grid**: Used for two-dimensional layouts including the hero section (`.hero-section`), interest and skill card grids (`.card-grid`, `.skills-grid`), project layout (`.projects-grid`), and two-column page layouts (`.two-column-layout`).
- **Flexbox**: Used for localized component alignment including the sticky header (`.header-inner`), header controls (`.header-controls`), navigation links (`.nav-list`), button groups (`.hero-actions`, `.form-actions`), skill tags (`.tag-list`), card internal alignment (`.card`), and footer layout (`.footer-inner`, `.footer-links`).
- **CSS-Only Light & Dark Theme**: Centralized CSS custom properties in `:root` with dark theme overrides via `:root:has(#theme-toggle:checked)`, maintaining readable contrast and smooth transitions.
- **CSS-Only Responsive Navigation**: Accessible checkbox-driven mobile menu toggle (`.nav-toggle-input` / `.site-nav`) that expands into a horizontal navigation bar on tablet and desktop screens.

## Testing and Validation

### 1. W3C HTML & CSS Validation
1. Visit [https://validator.w3.org/](https://validator.w3.org/) and [https://jigsaw.w3.org/css-validator/](https://jigsaw.w3.org/css-validator/).
2. Validate all five HTML files (`index.html`, `about.html`, `skills.html`, `projects.html`, `contact.html`) and `css/style.css`.

### 2. Responsive & Theme Testing (Chrome DevTools)
1. Serve the `portfolio` directory over localhost (`python -m http.server 8000` inside `portfolio/`).
2. Open `http://localhost:8000/index.html` in Chrome or Edge and open DevTools (`F12`).
3. Test device emulation across mobile (`375px`), tablet (`768px`), and desktop (`1280px+`) viewports for all five pages.
4. Verify zero horizontal overflow, working mobile menu toggle, working light/dark mode switch, keyboard tab navigation, and image scaling.

### 3. Google Lighthouse (Accessibility & SEO)
1. In DevTools, switch to the **Lighthouse** tab.
2. Select **Accessibility** and **SEO** (Mobile and Desktop) and click **Analyze page load** for each page.
