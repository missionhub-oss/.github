# Process Mission organization profile

[`profile/README.md`](profile/README.md) appears on the public overview of
[processmission-intern](https://github.com/processmission-intern).

The profile displays an animated SVG linked to the
[Mission Forge website](https://processmission-intern.github.io/mission-forge/).

## Visual assets

[`mission-forge-light.svg`](profile/mission-forge-light.svg) and
[`mission-forge-dark.svg`](profile/mission-forge-dark.svg) use the Mission Forge
website's charcoal, paper and vermilion palette, MF lettering and orbital shapes.
The README selects the image with `prefers-color-scheme`.

Each SVG contains a 30-second sequence: Mission Forge, Learn, Build, Contribute
and Grow. CSS animates the typography and geometric artwork. With
`prefers-reduced-motion: reduce`, the opening composition remains visible.
All lettering uses system fonts, and each SVG is self-contained.

Edit both theme files when changing the composition or copy.
The animated SVG presentation is inspired by
[humanfia's organization profile](https://github.com/humanfia/.github/tree/main/profile).

## Validation

Validate the SVG documents with `xmllint --noout profile/*.svg` and inspect both
themes as images in a browser. Check the complete animation, reduced motion,
narrow layouts, and the links rendered by GitHub before publishing.

## License

[MIT](LICENSE).
