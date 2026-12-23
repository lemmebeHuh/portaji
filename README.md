# Sang Kala Aji (Kalla) · Portfolio

Personal portfolio of **Sang Kala Aji (Kalla)**, web developer and content creator based in Bandung, Indonesia.

**Live site:** [skalla.site](https://skalla.site)

## Overview

A single-page, static portfolio that presents:

- **About:** a short introduction, skill tags, and a download link for the CV.
- **Selected work:** web projects, social media content, video, and visual design, with swipeable galleries and a full-screen viewer.
- **Experience:** a timeline of roles and education, plus a skills summary.
- **Contact:** links to professional profiles and a copy-to-clipboard email address.

## Features

- Light and dark themes, switched with a circular reveal animation and remembered between visits.
- Animated fog background (Vanta.js + Three.js), recolored for each theme.
- Responsive layout tuned for mobile and desktop, with a floating navigation bar that collapses to a menu on small screens.
- Galleries that auto-advance and pause on interaction, with keyboard support in the viewer.
- Lightweight assets: gallery images are served as WebP and the viewer loads the originals on demand.
- Search metadata: Open Graph and Twitter cards, JSON-LD (`Person`, `WebSite`, `ProfilePage`), canonical URL, `sitemap.xml`, and `robots.txt`.
- Accessible basics: semantic landmarks, focus styles, `prefers-reduced-motion` support, and alt text on images.

## Tech stack

- HTML, CSS, and vanilla JavaScript in a single `index.html`, with no build step.
- [Inter](https://rsms.me/inter/) typeface via Google Fonts.
- [Vanta.js](https://www.vantajs.com/) with [Three.js](https://threejs.org/) for the background.
- Hosted on [Vercel](https://vercel.com/).

## Project structure

```
index.html            Single-page site (markup, styles, and scripts)
cv/                   Downloadable CV (PDF)
work/                 Gallery media (images, video, thumbnails in work/thumb/)
og-kalla.jpg          Social share image (1200 × 630)
profile-hero.webp     Optimized profile photo
logo.webp             Optimized logo
sitemap.xml           Sitemap for search engines
robots.txt            Crawler directives
```

## Running locally

No dependencies or build step are needed. Serve the folder with any static server:

```bash
# Python 3
python3 -m http.server 8000

# or Node.js
npx serve .
```

Then open <http://localhost:8000>.

## Updating content

- **Projects and galleries:** edit the `cases` array in the script at the bottom of `index.html`. Each case lists its media, title, tools, and links.
- **Experience and skills:** edit the timeline and tag lists in the Experience section of `index.html`.
- **CV:** replace `cv/CV-Sang-Kala-Aji-EN.pdf` with the new file, keeping the same name.
- **Social share image:** replace `og-kalla.jpg` at 1200 × 630 pixels.

## Deployment

The `main` branch is deployed automatically to production by Vercel. Changes merged into `main` are live at skalla.site within a minute.

## Contact

- Email: [sangkalaaji98@gmail.com](mailto:sangkalaaji98@gmail.com)
- LinkedIn: [linkedin.com/in/sangkalaaji](https://linkedin.com/in/sangkalaaji)
- GitHub: [github.com/lemmebeHuh](https://github.com/lemmebeHuh)
- Instagram: [@aji___sk](https://www.instagram.com/aji___sk/)

## License

All rights reserved. The content, photographs, and design of this portfolio belong to Sang Kala Aji. Please do not reuse them without permission.
