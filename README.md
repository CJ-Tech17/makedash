# makedash

A lightweight FSCSS library for customizable animated dash effects.

`makedash` provides six CSS-based constructs built with SVG masks, `stroke-dasharray`, and FSCSS `uri()`. It requires **FSCSS 1.2.7 or later**.

## Features

- Six animated dash constructs.
- Customizable color, size, stroke, and animation speed through CSS custom properties.
- SVG artwork embedded through `uri()`; no external SVG assets are required.
- Reduced-motion support through `prefers-reduced-motion`.

## Installation

Download `makedash.fscss` into your project and import the definitions:

```fscss
@import((
  _ as dash,
  dash-pack,
  dash-spinner,
  dash-arc,
  dash-ring,
  dash-line,
  dash-box,
  dash-draw,
  dash-root,
  dash-base,
  dash-color,
  dash-size,
) from makedash)
```

## Quick start

Use the complete preset:

```fscss
@import((dash-pack) from makedash)

@dash-pack()

:root {
  --dash-color: #6ea8ff;
  --dash-size: 48px;
  --dash-speed: 1s;
}
```

Then add the corresponding classes to your markup:

```html
<span class="dash dash-spinner" aria-label="Loading"></span>
<span class="dash dash-arc" aria-label="Loading"></span>
<span class="dash dash-ring" aria-label="Loading"></span>
<div class="dash dash-line" aria-hidden="true"></div>
<span class="dash dash-box" aria-label="Loading"></span>
<span class="dash dash-draw" aria-hidden="true"></span>
```

For the browser runtime, include FSCSS 1.2.7 or later as documented by the FSCSS project.

## Constructs

| Construct | Effect |
| --- | --- |
| `dash-spinner` | Short-arc linear spinner |
| `dash-arc` | Longer arc with eased rotation |
| `dash-ring` | Rotating dashed circle |
| `dash-line` | Horizontally sliding dashes |
| `dash-box` | Rotating rounded dashed square |
| `dash-draw` | Full ring with a breathing opacity/scale animation |

The primary export `_` can be aliased during import:

```fscss
@import((_ as dash) from makedash)
@dash(.my-spinner, 3)
```

## Customization

The library exposes these definitions:

- `@dash-color(color)` — sets `--dash-color`.
- `@dash-size(size)` — sets `--dash-size`.
- `@dash-root(root)` — establishes default custom properties and reduced-motion handling.

`dash-line` has a separate width property so its horizontal length is not coupled to the square construct size:

```css
:root {
  --dash-line-width: 180px;
}
```

Individual construct definitions also accept a class selector and stroke-width argument. For example:

```fscss
@dash-spinner(.custom-loader, 4)
```

## Reduced motion

When the user requests reduced motion, the `dash-root()` definition disables animations on elements whose class names contain `dash-`.

## Requirements and compatibility

- FSCSS **1.2.7 or later** (`uri()` support).
- A browser with CSS masks and CSS custom-property support.

The source has been prepared for FSCSS 1.2.7+. Verify compilation and rendering in your target browser/runtime before using it in production.

## License

MIT. See [LICENSE](LICENSE).
