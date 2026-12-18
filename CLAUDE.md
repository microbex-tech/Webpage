# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

There is no build, lint, package manager or test suite. The site is plain static HTML, CSS and inline JavaScript.

- Preview locally: `python -m http.server 8080` from the repo root, then open http://localhost:8080. The `static-site` entry in `.claude/launch.json` runs the same command.
- Opening a page directly from disk also works, but the preview server is closer to production.
- There are no automated tests. Verify changes by checking the page in a browser at about 1440px, 1024px and 375px wide, and confirm there are no console errors.

## Deployment and branches

- `main` is the production branch. Cloudflare Pages deploys it automatically to https://microbex.in.
- `development` is where work goes. Merge `development` into `main` through a PR, and never push straight to `main`.
- Do not commit, push, merge or open a PR unless the user asks for it.

## Architecture

- Pages: `index.html` (home), `about.html`, `food-nutrition.html`, `technology.html` and `contact.html`. Each page has its own header, footer and mobile menu markup, so a header change has to be made on every page.
- Styling: one shared stylesheet, `assets/css/style.css`. Design tokens (brand colours, max width, radii, shadows) are CSS custom properties on `:root` at the top of the file. Breakpoints are `max-width` queries at 1080px, 900px, 560px and 400px. The 1080px block stacks the side-by-side cards and holds most of the mobile rules.
- JavaScript: there is no shared script file. The mobile menu toggle, the reveal-on-scroll observer and (on the home page) the hero video playlist are inline `<script>` blocks at the bottom of each page. Copy the same blocks when adding a page.
- Scroll reveal: the `<head>` script adds the `js` class to `<html>`. Elements with `.reveal` start hidden only when `.js` is present, and the observer adds `.is-visible` on entry and removes it on exit, so animations replay on each scroll. Reduced-motion users get no animation.
- Card pattern: the Food and Tech pages are built from reusable card types: full-width cards (`.snack-card`, `.feature-card`), side-by-side pairs (`.duo-layout` with `.duo-card`), image-only cards (`.values-card` with `.values-img`) and link cards on the home page (`.home-card`, where the whole card is an `<a>`). Desktop cards are 440px tall, and phones switch to auto height.
- Card images: many card images are WebP files that contain printed text. The CSS shows only the photo region by cropping with `container-type: size` and `cqw`/`cqh` units, using hand-measured offsets. If you swap a source image, the crop values for that card must be recomputed, and a card's crop only applies to the file it was measured against.
- Fonts: Inter is the body font. Lora is loaded from Google Fonts on the food and technology pages only.
- Form: the contact form posts to FormSubmit (`formsubmit.co/contact@microbex.in`). Submissions only work after the one-time FormSubmit activation for that address.

## Leftover files

`Coming soon Index.html`, `indexV1.html`, `assets/css/style V1.css`, `assets/js/index.html`, the empty `pages/` folder and `assets/images/hero-microbex.png` look unused. Check that nothing links to them before deleting any of them.

## Workflow reference

`Doc/DEVELOPMENT_WORKFLOW.md` has the branch and release steps. Its testing checklist is the pre-merge check: mobile layout, images and videos loading, navigation links, layout in a browser, and no console errors.
