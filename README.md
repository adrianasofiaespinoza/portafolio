# Portfolio — Adriana Espinoza

My personal portfolio: a single-page site that presents who I am, the web projects I've built, my skills and how to contact me.

**Live site:** https://portafolio-phi-umber-76.vercel.app/

![Portfolio hero section](docs/screenshot.png)

## Features

- One page with five sections: hero, about, featured works, skills and contact.
- Featured works gallery with a screenshot, stack and link to the live demo of each project.
- Scroll animations and parallax built with Motion.
- Responsive layout with a mobile navigation menu.
- SEO and link previews: meta tags, Open Graph image and static HTML content that search engines can read before JavaScript loads.

## Tech stack

- React 19 + TypeScript
- Vite 6
- Tailwind CSS 4
- Motion (animations) and lucide-react (icons)
- Deployed on Vercel

## Run it locally

Requirements: Node.js 20 or newer and npm.

```bash
git clone https://github.com/adrianasofiaespinoza/portafolio.git
cd portafolio
npm ci
npm run dev        # http://localhost:3000
```

Other scripts:

```bash
npm run lint       # type-check with tsc
npm run build      # production build in dist/
npm run preview    # serve the production build locally
```

## Project structure

```
index.html              SEO meta tags and static fallback content
public/                 favicon and Open Graph preview image
src/App.tsx             page layout and section order
src/components/         one component per section, plus animation helpers
src/assets/images/      project screenshots and avatars
```

## What I learned

[COMPLETAR]
