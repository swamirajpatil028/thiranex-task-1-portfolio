# Personal Portfolio Website – Swamiraj Ramesh Patil

A multi-page personal portfolio website built with pure HTML5 and CSS3 as part of my web development internship Task 1. The project focuses on clean semantic HTML5 structure, WCAG accessibility practices, and foundational SEO.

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

## Semantic HTML5 Elements Used

- `<header>` and `<footer>` for consistent page branding and closing information.
- `<nav>` for primary and footer navigation menus.
- `<main>` to wrap the primary content of each page.
- `<section>` and `<article>` for grouped topics and self-contained content cards.
- `<aside>` for supporting profile summaries, learning focus notes, and academic details.
- `<figure>` and `<figcaption>` for images with explanatory captions.
- `<address>` for student and college details.
- `<fieldset>` and `<legend>` in `contact.html` to group related form fields.

## Accessibility Features

- `lang="en"` declared on every `<html>` element.
- Skip-to-main-content link at the top of every page for keyboard and screen-reader users.
- Visible `:focus-visible` outlines on links, buttons, and form inputs.
- `aria-current="page"` on the active navigation link and `aria-label` on navigation landmarks.
- Descriptive `alt` text for meaningful images and empty `alt=""` for decorative divider images.
- Explicit `<label>` elements, `aria-describedby` hints, and native HTML5 validation attributes (`required`, `minlength`, `maxlength`, `type="email"`) on the contact form.

## Testing and Validation

### 1. W3C HTML Validator
1. Visit [https://validator.w3.org/](https://validator.w3.org/).
2. Choose **Validate by File Upload** or **Validate by Direct Input**.
3. Test each of the five HTML files (`index.html`, `about.html`, `skills.html`, `projects.html`, `contact.html`) and confirm there are zero errors.

### 2. Google Lighthouse (Accessibility & SEO)
1. Serve the `portfolio` directory over localhost (for example, `python -m http.server 8000` inside `portfolio/`).
2. Open `http://localhost:8000/index.html` in Google Chrome or Microsoft Edge.
3. Press `F12` to open DevTools and switch to the **Lighthouse** tab.
4. Select **Accessibility** and **SEO** (Mobile or Desktop) and click **Analyze page load**.
5. Repeat for the remaining pages (`about.html`, `skills.html`, `projects.html`, `contact.html`).
