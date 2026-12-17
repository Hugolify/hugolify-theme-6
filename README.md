# hugolify-theme-6

Theme 6 for Hugolify: white and black, Montserrat throughout, a large centred logo over an uppercase spaced menu, outline buttons, centred image blocks and square project thumbnails. Made for architecture and interior design studios.

## Install

Edit `config/_default/module.yaml`.

### V2

This module carries both styling layers, so it works with either design module. Declare it **first**, before the section modules, the core theme and the styling module: its mounts have to shadow theirs (the placeholders of the design system, the SASS variables and theme file of hugolify-theme-bootstrap).

```yml
imports:
  - path: github.com/hugolify/hugolify-theme-6/v2

  # Section modules
  - path: github.com/hugolify/hugolify-theme-projects/v2
  - path: github.com/hugolify/hugolify-theme-publications/v2

  # Core theme
  - path: github.com/hugolify/hugolify-theme/v2

  # Styling, one of the two
  - path: github.com/hugolify/hugolify-theme-design-system # CSS + design tokens
  # - path: github.com/hugolify/hugolify-theme-bootstrap   # SASS + Bootstrap 5
```

With **hugolify-theme-design-system** the theme comes from `assets/css/` and `assets/tokens/`; with **hugolify-theme-bootstrap** it comes from `assets/sass/`.

**Minimum versions:**

- hugolify-theme **v2.65.0** or later: the theme centres the image blocks and the lists of entries through `params.blocks.<type>.ui`, which the core reads from that version
- @uncinq/css-components **1.32.0** and @uncinq/component-tokens **1.16.0** or later, in the site's `node_modules`, with the design system: the buttons read their letter-spacing (`--btn-letter-spacing`) from there. Run `npm update` in a site that installed older ones
- hugolify-theme-bootstrap **v1.41.0** or later, with Bootstrap: it reads the alignment of the blocks (`block-align-*`, and `$block-align`, which the theme sets to `start`) and the carousel classes of the core on the selected and latest blocks
- hugolify-theme-design-system **1.53.0** or later, with the design system: it loads the palette set by `params.palette` (hugolify-theme-palettes); older versions keep the grey and sienna defaults of @uncinq/design-tokens

Built and checked against hugolify-theme v2.84.0, hugolify-theme-design-system 1.51.1, hugolify-theme-projects v2.3.0 and hugolify-theme-publications v2.8.0. The SASS layer was built and checked against hugolify-theme v2.88.0, hugolify-theme-bootstrap v1.41.0, hugolify-theme-projects v2.4.0 and hugolify-theme-publications v2.8.0.

Update with `hugo mod get github.com/hugolify/hugolify-theme/v2@latest` (same for the section modules).

### What the theme sets

Besides the CSS, `hugo.yml` sets these site parameters, which a site overrides in its own `params.yaml`:

- `projects.thumbnail`: square project thumbnails (`416x416`), where the projects module crops them 4:3. The same square for `casestudies`, `expertises`, `jobs`, `places`, `products`, `realestates` and `services`
- `posts.thumbnail` and `events.thumbnail`: portrait thumbnails (`306x459`), the size of the press covers of the publications module, so posts, events and publications share one look
- `blocks.figure.ui`, `blocks.latest.ui` and `blocks.selected.ui`: `align: center`, so these blocks centre their heading, their buttons and a row of cards shorter than the grid. A block still picks another alignment in the admin (`ui` > `align`)
- `palette: mono`: the colours, see below

## Colours

With hugolify-theme-design-system, the colours come from [hugolify-theme-palettes](https://github.com/hugolify/hugolify-theme-palettes), imported by this module: **mono** by default (black and white on cool greys, pale light and neutral grounds). Another palette of the module in the site's `config/_default/params.yaml`:

```yml
palette: sand
```

The theme reads semantic colours only: the header takes `--color-brand` (black in mono), the footer `--color-text`. With hugolify-theme-bootstrap the colours stay those of `assets/sass/abstracts/_variables.sass`, the palettes do not apply.

With hugolify-theme-bootstrap the box of a card image does not follow the thumbnail: `assets/sass/theme/components/_item.sass` sets it to the same square and portrait (`--bs-aspect-ratio`). A site that changes these thumbnails sets `--bs-aspect-ratio` to match in its `assets/sass/site.sass`.

## Font

Montserrat (variable, weights 100 to 900, normal and italic, latin subset) is self-hosted from `static/assets/fonts/`. It is licensed under the SIL Open Font License 1.1, see `OFL-montserrat.txt`.

## Documentation

- [Hugolify documentation](https://www.hugolify.io/docs/)
- [Design modules](https://www.hugolify.io/docs/customization/design/): design system and Bootstrap compared

## Design tokens

The design-system layer is authored as [DTCG](https://www.designtokens.org/) token files under `assets/tokens/theme/` and compiled to custom properties with [Style Dictionary](https://styledictionary.com/):

```bash
npm install
npm run build
```

This writes `assets/css/tokens/theme/**.css` plus the `assets/css/tokens/theme.css` barrel, both committed: Hugo reads the generated CSS, never the JSON. Run it after touching any token file, and never edit the generated CSS by hand: the next build overwrites it.

These tools only build the tokens here, a site never needs them: `hugo mod npm pack` reads `package.hugo.json`, which lists no dependency, instead of `package.json`.

Hand-written CSS lives in `assets/css/theme/`, one partial per component, layout or page (`components/item.css`, `layouts/header.css`, `pages/project.css`...), and is imported by `assets/css/theme.css`. Values that are design decisions belong in a token file, not in the CSS.

## SASS

The hugolify-theme-bootstrap layer needs no build step: Hugo compiles it with the site's stylesheet.

- `assets/sass/abstracts/_variables.sass` shadows the file of the same name in hugolify-theme-bootstrap, which it replaces whole: the variables of Bootstrap and of Hugolify, set to the values of the token files (colours, Montserrat, sizes, square corners, buttons, dropdowns), plus the few variables of the theme itself (`$header-logo-height-expand`, `$logo-font-size`...)
- `assets/sass/theme.sass` shadows the empty placeholder hugolify-theme-bootstrap imports after its own styles, and imports `assets/sass/hugolify-theme-6.sass`
- `assets/sass/theme/` holds one partial per component, layout or page, named after the CSS partial it mirrors (`components/_item.sass` for `components/item.css`)

A site overrides these variables in its own `assets/sass/abstracts/_variables-site.sass`, read right after, and adds its rules in `assets/sass/site.sass`. To put a font of its own in front of Montserrat, it falls back on Bootstrap's custom property: `$font-family-base: "My Font", var(--bs-font-sans-serif)`. Written after a name, the list `$font-family-sans-serif` would nest in parentheses and the browser would drop the whole value.

## Releasing

Tags are `v`-prefixed (`v2.0.0`): a `/v2` module path is only resolvable from a `v2.x.y` semver tag.

```bash
npx release-it
```

## Licensing

Hugolify is free for personal or commercial projects (MIT license)
