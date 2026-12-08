# hugolify-theme-6

Theme 6 for Hugolify: white and black, Montserrat throughout, a large centred logo over an uppercase spaced menu, outline buttons, centred image blocks and square project thumbnails. Made for architecture and interior design studios.

## Install

Edit `config/_default/module.yaml`.

### V2

This module styles the **design system** only for now: it shadows the design system's `assets/css/theme.css` and `assets/css/tokens/theme.css` placeholders and brings no SASS for hugolify-theme-bootstrap. Declare it **first**, before the section modules, the core theme and the design system: its mounts have to shadow theirs.

```yml
imports:
  - path: github.com/hugolify/hugolify-theme-6/v2

  # Section modules
  - path: github.com/hugolify/hugolify-theme-projects/v2
  - path: github.com/hugolify/hugolify-theme-publications/v2

  # Core theme
  - path: github.com/hugolify/hugolify-theme/v2

  # Styling
  - path: github.com/hugolify/hugolify-theme-design-system
```

**Minimum versions:**

- hugolify-theme **v2.65.0** or later: the theme centres the image blocks and the lists of entries through `params.blocks.<type>.ui`, which the core reads from that version
- @uncinq/css-components **1.32.0** and @uncinq/component-tokens **1.16.0** or later, in the site's `node_modules`: the buttons read their letter-spacing (`--btn-letter-spacing`) from there. Run `npm update` in a site that installed older ones

Built and checked against hugolify-theme v2.84.0, hugolify-theme-design-system 1.51.1, hugolify-theme-projects v2.3.0 and hugolify-theme-publications v2.8.0.

Update with `hugo mod get github.com/hugolify/hugolify-theme/v2@latest` (same for the section modules).

### What the theme sets

Besides the CSS, `hugo.yml` sets these site parameters, which a site overrides in its own `params.yaml`:

- `projects.thumbnail`: square project thumbnails (`416x416`), where the projects module crops them 4:3. The same square for `casestudies`, `expertises`, `jobs`, `places`, `products`, `realestates` and `services`
- `posts.thumbnail` and `events.thumbnail`: portrait thumbnails (`306x459`), the size of the press covers of the publications module, so posts, events and publications share one look
- `blocks.figure.ui`, `blocks.latest.ui` and `blocks.selected.ui`: `align: center`, so these blocks centre their heading, their buttons and a row of cards shorter than the grid. A block still picks another alignment in the admin (`ui` > `align`)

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

## Releasing

Tags are `v`-prefixed (`v2.0.0`): a `/v2` module path is only resolvable from a `v2.x.y` semver tag. The theme starts on `v2.0.0-0` prereleases; the next one, then the stable `v2.0.0`:

```bash
npx release-it prerelease
npx release-it major
```

A site takes a prerelease by its exact version: `hugo mod get github.com/hugolify/hugolify-theme-6/v2@v2.0.0-0`.

## Licensing

Hugolify is free for personal or commercial projects (MIT license)
