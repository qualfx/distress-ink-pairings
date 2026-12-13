# Tim Holtz Distress Ink Color Pairing

Pick a Tim Holtz Distress color and see which others go with it. Built for card makers and paper crafters who want to choose inks that work together, and keep track of the ones they own.

**Live site: <https://qualfx.github.io/distress-ink-pairings/>**

![Pairing an ink](docs/screenshots/pair.png)

It is a single self-contained page (`index.html`). There is no build step, no dependencies and no server. It works on a phone, and you can also open the file directly in a browser.

## Features

### Pair an ink
- **184 colors** from the Distress family: 73 Inks, 72 Oxides, 36 Seasonals and 3 Metallics. Oxides that share a name with an ink are listed separately, because they look different.
- Pick any color and get matches for six pairing styles: **Opposite**, **Neighbors**, **Trio**, **Softer opposite**, **Quartet** and **Light & dark**. Each style has a short plain-language explanation.
- Matches are worked out on an artist's color wheel (red, yellow and blue as the primaries), then snapped to the closest real color you can buy.
- **Page theme (off by default):** switch it to Trio or Quartet and the page re-colors itself from the ink you picked.
- Seasonal and metallic swatches get a glitter overlay, since the real products are shimmery.

### Product badges, filter and sort
- Every color shows **badges for the products it comes in**: ink pad, re-inker, mini ink, spray stain, paint, crayon, embossing glaze, archival ink, spritz, the four oxide products, and seasonal mica stain and crayon.
- **Filter** by one or more product lines. The filter also limits which colors are suggested as matches.
- **Sort** by Rainbow (the default), color group, A to Z, or owned first.
- A **Sold as** list on each color's page shows every product it comes in.

![Filter panel](docs/screenshots/filter.png)

### My inventory
- A checklist of every color with a toggle for each product it comes in, so you can quickly tick everything you own. Each row has an All / Clear shortcut.
- Products you own show **green with a check** in the grid and in the Sold as list.
- Filter the grid to **only products you own**, or sort owned colors first.
- Your list is saved in your browser's local storage, on that device only.
- **Export and Import** use a plain JSON file, so you have a backup and can move to another phone. If you have unsaved changes and haven't exported in a while, the page reminds you.

![My inventory](docs/screenshots/inventory.png)

### Card scenes
- Eight scene presets (sunrise, sunset, night sky, ocean, forest, galaxy and more), each with three ink recipes, listed top to bottom for blending.
- Optionally hide the sun, moon and ground to focus on the sky.

![Card scenes](docs/screenshots/scenes.png)

### On a phone
The layout is built for small screens: large tap targets, collapsing Filter and Sort menus, and no sideways scrolling.

![On a phone](docs/screenshots/mobile.png)

## Inventory file format

Export produces a small JSON file that other tools can read:

```json
{
  "app": "distress-ink-pairings",
  "format": "inventory",
  "version": 1,
  "exported": "2026-12-13T08:00:00.000Z",
  "productLines": { "ink-pad": "Ink pad", "oxide-spray": "Oxide spray", "...": "..." },
  "items": [
    { "name": "Tattered Rose", "type": "ink", "hex": "#C97A86", "products": ["ink-pad", "reinker", "paint"] },
    { "name": "Tattered Rose", "type": "oxide", "hex": "#F1CFC4", "products": ["oxide-pad"] }
  ]
}
```

`type` is one of `ink`, `oxide`, `seasonal` or `metallic`. Import ignores entries it doesn't recognize and tells you how many it skipped.

## About the colors

- Swatches are **approximate screen colors**. Real inks shift with paper, layering and water, so always test on your own cardstock.
- Oxide and seasonal swatches were sampled from the product photos on timholtz.com; the ink swatches were estimated by eye.
- The color list and each color's product lines are refreshed monthly from the product pages on [timholtz.com](https://timholtz.com/products/ranger-ink.html).

## Run it locally

Open `index.html` in a browser. To serve it instead, any static file server works, for example:

```powershell
npx serve .
```

The site is hosted with GitHub Pages straight from the `main` branch.

## Disclaimer

This is an unofficial fan project. It is not affiliated with or endorsed by Tim Holtz or Ranger Ink. Distress, Distress Oxide and related names are trademarks of their owners.
