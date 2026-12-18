# Circular carousel

![carousel](preview/carousel.gif)

A WebGL carousel that wraps images around a cylinder. Drag it, throw it (with inertia), scroll it, or let it turn by itself. Hovering a card darkens it and reveals a second image through a centred mask. On phones the ribbon turns vertical. No libraries.

Open `demo/index.html` to try it and tune it with sliders.

## Use

```html
<link rel="stylesheet" href="src/carousel.css">

<main aria-label="Carousel" tabindex="0"><div id="scene"></div></main>
<div class="corners" aria-hidden="true"><i></i><i></i><i></i><i></i></div> <!-- optional -->
<nav aria-label="Select item"></nav>

<script>
  window.CAROUSEL = {
    background: '#ffffff',   // must match the page background
    speed: .12,              // autoplay (0 = off)
    gap: 4,                  // px between cards
    radius: 2.65,            // cylinder radius, in card heights
    perspective: 3,          // camera distance, in card heights
    items: [
      { image: 'img/one.webp', hover: 'img/one-poster.webp', label: 'Project one', href: '/projects/one' },
      // ...
    ],
    onOpen: (item, { card, point }) => { /* optional: open your own detail view instead of following href */ }
  };
</script>
<script src="src/lens.js"></script>
<script src="src/carousel.js"></script>
```

Item fields: `image` (required), `hover` (shown on hover, defaults to `image`), `label`, `href`, `ratio` (force a width/height ratio, e.g. `1` for a square card).

Use about 8–14 images of similar height. WebP around 640 px tall keeps it fast. The dots in `<nav>` jump to a card and can be dragged to scrub.

## Font

The default font is **TeX Gyre Heros**, an open-source Helvetica clone, included in `src/fonts/` with its licence (GUST Font License, free to use and embed on the web). No commercial font is used or shipped.

## Credit

MIT licensed. If you use it, please credit the creator in your legal pages (Privacy or Impressum) with a direct link to **https://alessiolavigna.com**, for example:

> Carousel by [Alessio Lavigna](https://alessiolavigna.com)
