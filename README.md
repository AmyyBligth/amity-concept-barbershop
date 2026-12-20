# Vesper Blade

Concept site by Amity Luna Studio — a fictional business, created as a studio concept piece.

A barbershop that sells one hour in one chair. The signature: drag the straight razor sideways across the hero to wipe the hot-towel steam off the photo.

## How it is built

- `index.html`: one HTML file with all CSS and JS inline. The motion libraries are inlined into the file, not loaded from a CDN: GSAP 3 with ScrollTrigger, and Lenis, both free to use under their licences (GSAP standard "no charge" licence, Lenis MIT).
- `assets/`: the photos, as optimised WebP. The hero image is preloaded and the rest are lazy-loaded.
- Fonts come from Google Fonts.
- The site respects `prefers-reduced-motion`: smooth scrolling is turned off and idle motion slows down, but it never stops.
- Published with GitHub Pages from `main`, root.

## Imagery

Imagery is stock photography from Pexels (free licence, https://www.pexels.com/license/), cropped and recompressed. Pexels photo ids: 12464837, 10024232, 8867486, 19287846, 9456810, 7697441. The footer says "Imagery: stock/AI-assisted".
