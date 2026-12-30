# YEBO

Responsive landing page for a vintage bike shop.

**[Live demo](https://nimbleninja.github.io/YEBO/)**

## Tech stack

- HTML5, BEM
- SCSS
- JavaScript, jQuery
- [Slick](https://kenwheeler.github.io/slick/) slider
- Google Fonts (Lato)
- [Prepros](https://prepros.io) for the build

## Highlights

- **Responsive layout** from wide desktop screens down to mobile, with a burger menu
- **Mosaic shop grid** with tiles of different sizes
- **Reusable blocks**: BEM modifiers such as `brands_reverse` give sections a mirrored layout without duplicating styles
- **Clear structure**: sources are kept apart from the build, with the header, footer and SCSS split into partials
- **Lightweight custom JS**: a few short functions for the menu, slider and background images

## Page sections

Header · Hero · New generation · Bike models · Tweet slider · Shop · Email subscription form · Footer

## Project structure

```
#sourse/      source files (Kit, HTML partials, SCSS, JS)
css/, js/     compiled files
img/          images
index.html    compiled page
```

## Getting started

Open `index.html` in a browser. To make changes, add the project folder to Prepros and edit the files in `#sourse/`.
