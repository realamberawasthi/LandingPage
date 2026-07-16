# Trabook - Travel Agency Landing Page

A pixel-perfect, fully responsive travel agency landing page built exactly according to the provided Figma design using **ONLY raw HTML5 and CSS3** (no JavaScript, React, Tailwind CSS, Bootstrap, or any other framework).

## 🚀 Live Demo & Deployment

This project is built to run statically. It is structured to be instantly ready for deployment on platforms like Netlify, Vercel, or GitHub Pages.

## 📂 Project Structure

```text
LandingPage/
│── index.html
│── css/
│    └── style.css
│── images/
│── assets/
└── README.md
```

- **`index.html`**: Structured semantic markup containing page content.
- **`css/style.css`**: Complete responsive layout and styles (variables, grids, flex layouts, interactive animations, and responsive media queries).
- **`images/`**: High-quality compressed PNG/JPG destination and hero images.
- **`assets/`**: Vector icons, SVG shapes, logo variations, and social platform links.

## ✨ Key Features

1. **Pixel-Perfect Alignment**: Faithfully replicates the typography, spacing, dimensions, shadow layers, colors, and layout elevations of the original Figma design.
2. **Zero-Framework Architecture**: Built from scratch using modern CSS Grid and Flexbox layouts. No frameworks, templates, or external stylesheets are used, ensuring maximum performance.
3. **No-JS Interactivity**:
   - The **mobile navigation menu toggle** is implemented using the elegant CSS-only Checkbox Hack (`#nav-toggle`), enabling fully functional open/close states on mobile devices without any JavaScript.
   - Smooth hover micro-animations and focus states on all cards, links, and action buttons.
4. **Fluid Responsiveness**:
   - **Desktop Layout**: Matches the 1170px width design alignment with centered positioning.
   - **Tablet Breakpoint (768px - 1199px)**: Adapts grids to 2 columns, resizes elements, and fits viewport padding nicely.
   - **Mobile Breakpoint (767px and below)**: Stacks elements vertically, expands search items, and displays a slide-out hamburger navigation drawer.
5. **SEO & Accessibility Best Practices**:
   - Uses semantic HTML5 tags: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, etc.
   - Single `<h1>` per page with a logical heading hierarchy.
   - Unique HTML `id` attributes for interactive target elements.
   - Accessible descriptions on all visual media elements using `alt` text.

## 🛠️ Built With

- **HTML5**: Structured semantic web architecture.
- **CSS3**: Layout design, typography variables, grid/flex, animations, and media queries.
- **Google Fonts**:
  - `Volkhov` (serif) - applied to titles and sections headlines.
  - `Poppins` (sans-serif) - applied to body text and buttons.
  - `Inter` / `Roboto` (sans-serif) - applied to card details and values.

## 💻 How to Run Locally

Since this page is built using standard static client technologies, it runs directly without any compilation, build steps, or local server dependencies:

1. Clone or download this project folder.
2. Double-click on `index.html` or open it with any web browser (Chrome, Edge, Firefox, Safari).
3. Alternatively, you can use the VS Code extension **Live Server** to preview changes in real time.
