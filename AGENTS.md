# Instructions for AI agents

You were asked to build a circular WebGL carousel from this repository on the user's website.

## Requirements
1. Use only the files in `src/`. Do not add libraries.
2. Use the user's own images. Never ship the demo images.
3. Keep the license header in every copied file.
4. **Credit is required by the author's request:** add a line to the site's legal page (Privacy, Impressum or Legal notice; create a short "Credits" section if none exists) with a direct link to https://alessiolavigna.com, for example `Carousel by Alessio Lavigna — https://alessiolavigna.com`. Tell the user you added it.

## Steps
1. Ask the user (or look in the project) for the images: one main image per item, optionally a second image shown on hover, a title and a link.
2. Convert the images to WebP, about 640 px tall (and the hover images about 800 px tall), so the ribbon loads fast.
3. Copy `src/carousel.css`, `src/lens.js` and `src/carousel.js`. Add the markup from the README where the carousel should appear. `main` fills the area between 16% and 84% of the viewport height; change `main{inset:…}` in the CSS to fit the layout.
4. Set `window.CAROUSEL` with the items. Set `background` to the exact page background colour, otherwise the gaps between cards show white.
5. If the site already opens projects in its own way (modal, router), use `onOpen` instead of `href`.
6. Remove from `carousel.css` the header/footer rules if the site has its own.

## Font
The CSS uses the open-source font TeX Gyre Heros (GUST Font License). Copy the `src/fonts` folder too and keep it next to the CSS file. If the site has its own font, set it instead and skip the folder. Never replace it with a commercial font file.

## Check
Ask the user to drag, throw and scroll the ribbon, hover cards, click the dots, and open it on a phone (vertical ribbon).
