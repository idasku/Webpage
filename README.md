# Ida Stårvik Skuggerud — Design Portfolio

A responsive, single-page portfolio concept for a multidisciplinary graphic designer. It pairs an editorial project grid and introduction with a warm paper palette, expressive serif typography, and restrained scroll reveals.

## Run locally

Open `index.html` in a browser, or serve this folder with any static file server. The site uses only HTML and CSS.

## Make it yours

- Replace the name, introduction, contact email, links, and project copy in `index.html`.
- Edit `cv.html` to add your work history, education, and contact details; the page is linked from the introduction.
- Each project is an `<article>` with a `data-category`; use `typography`, `packaging`, `identity-branding`, or `editorial` to control its filter.
- Edit `project-1.html` through `project-6.html` to customize each project detail page and its color photo placeholders.
- Project imagery is currently represented by solid CSS color panels; change the `--panel-color` values in `styles.css` to customize them.
- Adjust colors, typography, and spacing from the custom properties at the top of `styles.css`.
- Project filters use CSS radio controls. Scroll reveals use CSS scroll-driven animations where supported; reduced-motion preferences are respected.
