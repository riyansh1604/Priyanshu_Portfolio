# Priyanshu Dubey — Full Stack Developer Portfolio

A dark-themed personal portfolio for **Priyanshu Dubey**, a Computer Science graduate from **D Y Patil University**. He is passionate about **Full Stack Web Development**, building real-world digital products, and creating scalable, engaging user experiences using the MERN stack, UI/UX, REST APIs, and backend development.

Built with **React + TypeScript + Vite + Tailwind CSS + Framer Motion** and designed for deployment on **Vercel**.

## Contact Details

- Email: priyanshudubey0412@gmail.com
- LinkedIn: https://www.linkedin.com/in/priyanshu-dubey2/
- GitHub: https://github.com/riyansh1604

## Stack

- React 18 / TypeScript
- Vite (build tool)
- Tailwind CSS (utility-first styling)
- Framer Motion (animations + scroll effects)
- Lucide React (icons)
- Kanit font (Google Fonts, weights 300–900)

## Sections

1. **Hero** — name, tagline, video background, and call-to-action
2. **About** — bio, skills, and profile summary
3. **Services** — design, development, product-focused capabilities
4. **Projects** — portfolio case studies and live demos
5. **Contact** — email, WhatsApp, LinkedIn, and GitHub links

## Run locally

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build → /dist
npm run preview  # serve /dist locally
```

## Deploy to Vercel

Push to GitHub → import the repo at [vercel.com/new](https://vercel.com/new) → click Deploy. No environment variables required.

## Project structure

```text
src/
├── App.tsx                    # composes all sections
├── main.tsx                   # React entry
├── index.css                  # global styles + .hero-heading gradient
└── components/
    ├── HeroSection.tsx        # hero layout, video, CTA, and name block
    ├── AboutSection.tsx       # bio, animated text, and skills grid
    ├── ServicesSection.tsx    # service list and features
    ├── ProjectsSection.tsx    # portfolio project cards
    ├── ContactSection.tsx     # contact cards with icons
    ├── ContactButton.tsx      # primary CTA button
    ├── LiveProjectButton.tsx  # secondary CTA button
    ├── FadeIn.tsx             # animation wrapper
    ├── Magnet.tsx             # pointer-based magnetic effect
    └── AnimatedText.tsx       # reveal text animation
```

## Featured projects

| Project  | Live                                                           | Built with                     |
| -------- | -------------------------------------------------------------- | ------------------------------ |
| ResumeIQ | [resumeiq-harsh.vercel.app](https://resumeiq-harsh.vercel.app) | React, Gemini API, Vercel      |
| Notch    | [notch-zeta.vercel.app](https://notch-zeta.vercel.app)         | React, Tailwind, Framer Motion |

## Customisation

| Want to change                    | Open this file                                                |
| --------------------------------- | ------------------------------------------------------------- |
| Name, nav links, hero text        | `src/components/HeroSection.tsx`                              |
| About paragraph, skills list      | `src/components/AboutSection.tsx`                             |
| Services list                     | `src/components/ServicesSection.tsx` (`SERVICES` array)       |
| Projects, screenshots, live URLs  | `src/components/ProjectsSection.tsx` (`PROJECTS` array)       |
| Contact methods                   | `src/components/ContactSection.tsx` (`CONTACT_METHODS` array) |
| Project screenshots               | drop new images in `public/` and reference as `/filename.png` |
| Brand gradient, font, dark colour | `src/index.css` and `tailwind.config.js`                      |
| Page title, meta description      | `index.html`                                                  |

## Credits

Designed & built by **Priyanshu Dubey** · [LinkedIn](https://www.linkedin.com/in/priyanshu-dubey2/) · [GitHub](https://github.com/riyansh1604)
