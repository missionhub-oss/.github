# MissionHub organization profile

[`profile/README.md`](profile/README.md) appears on the public overview of
[missionhub-oss](https://github.com/missionhub-oss).

The profile displays an animated SVG hero matching the
[MissionHub website](https://missionhub-oss.github.io/website/) along with quick
links to core upstream tracks, weekly community meetings, MFCP, and community
groups.

## Visual assets

[`missionhub-light.svg`](profile/missionhub-light.svg) and
[`missionhub-dark.svg`](profile/missionhub-dark.svg) use the MissionHub
website's warm paper / obsidian palette, MissionHub red accent, dot-sea wave
background, kinetic orbital dial, and floating official emblem.
The README selects the matching theme with `prefers-color-scheme`.

CSS animates the dot-sea wave field, orbital rings, breathing glow, floating
emblem, live status pulse, and bottom track sweep. With
`prefers-reduced-motion: reduce`, all motion stops while preserving the layout.
All lettering uses system fonts, and each SVG is self-contained with an
embedded emblem image.

Edit both theme files when changing the composition or copy.

## Validation

Validate the SVG documents with `xmllint --noout profile/*.svg` and inspect both
themes rendered inside `<img>` tags in a browser before publishing.

## License

[MIT](LICENSE).
