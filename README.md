# Academic Atelier Website

A premium multi-page educational website built with HTML, Bootstrap 5, and custom CSS.

This project includes a fully connected set of pages for a modern online learning platform, including landing, courses, faculty, campus life, careers, pricing, testimonials, FAQ, and contact.

## Project Overview

Academic Atelier is designed as a high-end academic brand experience with:

- Editorial-style layouts
- Strong typography and visual hierarchy
- Responsive Bootstrap components
- Reusable page-level styling via dedicated CSS files

## Live Pages

- Home: index.html
- Courses: pages/courses.html
- Course Details: pages/course-details.html
- Pricing: pages/pricing.html
- Jobs/Careers: pages/jobs.html
- Faculty: pages/faculty.html
- Campus Life: pages/campus.html
- Testimonials: pages/testimonials.html
- FAQ: pages/faq.html
- Contact: pages/contact.html

## Tech Stack

- HTML5
- Bootstrap 5.3 (CDN)
- Custom CSS (per-page styles)
- Google Fonts (Manrope, Inter)
- Material Symbols icons

## Folder Structure

```text
webtech Assignment/
|-- index.html
|-- README.md
|-- css/
|   |-- index.css
|   |-- courses.css
|   |-- course-details.css
|   |-- pricing.css
|   |-- jobs.css
|   |-- faculty.css
|   |-- campus.css
|   |-- testimonials.css
|   |-- faq.css
|   |-- contact.css
|   |-- style.css
|-- pages/
|   |-- courses.html
|   |-- course-details.html
|   |-- pricing.html
|   |-- jobs.html
|   |-- faculty.html
|   |-- campus.html
|   |-- testimonials.html
|   |-- faq.html
|   |-- contact.html
|-- images/
|-- tailwindpages/
|   |-- courses
|   |-- cdetail
|   |-- price
|   |-- job
|   |-- facult
|   |-- clife
|   |-- faq
|   |-- testimonnal
```

## How To Run

You can run this project as a static site.

### Option 1: Open directly

1. Open index.html in your browser.

### Option 2: Run with a local server (recommended)

Using Python:

```bash
python -m http.server 5500
```

Then open:

```text
http://localhost:5500/index.html
```

Using Node (if installed):

```bash
npx serve .
```

## Design Notes

- Bootstrap is used for core layout, grid, responsive breakpoints, navbar, cards, forms, accordion, buttons, and utility spacing.
- Custom CSS adds brand identity, gradients, shadows, card interactions, and section-level polish.
- Each page has a dedicated stylesheet for easier maintenance.

## Navigation Status

- Main navigation is wired across pages.
- Footer and section links are mostly connected.
- Some placeholder links still use # for future policy/resources pages.

## Tailwind Source Files

The tailwindpages folder contains original Tailwind reference/source files used before conversion.

Converted Bootstrap pages now live in:

- index.html
- pages/
- css/

If no longer needed, tailwindpages can be removed.

## Author

Built for WebTech assignment project work.

