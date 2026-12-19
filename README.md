# 3D Developer Portfolio — Mahinder (Jani)

Interactive 3D personal portfolio website built with React, Three.js (`@react-three/fiber` & `@react-three/drei`), Tailwind CSS, and Framer Motion.

**Live Demo:** [janithe36-portfoliomahinder.vercel.app](https://janithe36-portfoliomahinder.vercel.app)

## Overview

Showcases projects, experience, technical skills, and a contact section with interactive 3D canvases (desktop workstation model, tech spheres, rotating Earth, and starfield background).

## Features

- **Interactive 3D Scenes:** Built with Three.js, React Three Fiber, and Drei (`Computers`, `Ball`, `Earth`, and `Stars` canvas components).
- **Smooth Motion & Transitions:** Section reveals and UI animations powered by Framer Motion and `react-parallax-tilt`.
- **Experience & Project Showcase:** Vertical timeline experience view and project cards linking to source repositories.
- **Contact Form:** Client-side email delivery integration via EmailJS.
- **Responsive Layout:** Adapts across desktop and mobile viewports with a slide-over navigation menu.

## Technology Stack

- **Core:** React 19, Vite 5, React Router DOM 7
- **3D Graphics:** Three.js, `@react-three/fiber`, `@react-three/drei`
- **Styling & Animation:** Tailwind CSS 3, Framer Motion, `react-parallax-tilt`, `react-vertical-timeline-component`
- **Forms:** EmailJS (`@emailjs/browser`)
- **Linting & Hosting:** ESLint 9, Vercel (`public/_redirects` included for SPA routing)

## Project Structure

```text
portfolio/
├── index.html
├── package.json
├── public/
│   ├── _redirects
│   └── desktop_pc/          # 3D GLTF model and textures
└── src/
    ├── App.jsx
    ├── Home.jsx
    ├── components/
    │   ├── About.jsx  Contact.jsx  Experience.jsx  Hero.jsx
    │   ├── Loader.jsx  Navbar.jsx  Tech.jsx  Works.jsx
    │   └── canvas/ (Ball, Computers, Earth, Stars)
    ├── constants/index.js
    ├── hoc/SectionWrapper.jsx
    └── utils/motion.js
```

## Getting Started

### Prerequisites

- Node.js 18+
- npm

### Installation & Local Development

```bash
git clone https://github.com/janithe36/portfolio.git
cd portfolio
npm install
npm run dev
```

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the production bundle |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint checks |

## Notes & Future Improvements

- Remove unused template placeholder data (`testimonials` in `src/constants/index.js`, currently not rendered in `Home.jsx`).
- Fix mismatched `live_website_link` entries for featured projects and replace the duplicate/legacy `emailjs-com` dependency with `@emailjs/browser`.
- Optimize 3D textures under `public/desktop_pc/textures/` to reduce repository and bundle download size.

## Author

- **Mahinder (Jani)** — [@janithe36](https://github.com/janithe36)

## License

No license file has been added yet. Confirm the intended license before redistributing.
