# Diagram format: D2 source, committed SVG

The IDesign design ([ADR 0001](0001-idesign-method.md)) needs layer, call chain and project network diagrams whose changes can be reviewed in a PR.

Diagrams are written in D2 and rendered to SVG. Both files are committed side by side in `docs/diagrams/`: `<name>.d2` is the source and the reviewed diff, `<name>.svg` is the build output that GitHub renders. Nobody edits an SVG by hand.

| Diagram | Source |
|---|---|
| IDesign layers and call rules | `.d2` |
| Call chain per core use case | `.d2` sequence diagram |
| Project network with critical path and float | A small script computes both from the activity list and writes the `.d2` |

Render with `d2 <name>.d2 <name>.svg`. The sample is [layers.d2](../diagrams/layers.d2) and its SVG:

![IDesign layers](../diagrams/layers.svg)

## Why

- **Reviewable:** the PR diff of a `.d2` file is text.
- **Light toolchain:** one binary, no Java, no headless browser.
- **One format:** the script emits D2, so every diagram renders the same way.

## Consequences

- The `.svg` can drift from its `.d2`. Re-render before committing. A CI drift check can be added when it bites.
- The network script lands with the project design, when the activity list exists.

## Considered options

- **Mermaid CLI.** Rejected: SVG export needs headless Chrome, and it has no critical path support.
- **PlantUML.** Rejected: needs Java, and a network with float is awkward.
- **Script only.** Rejected: we would own the layout code of every diagram type.
- **Hand-written SVG.** Rejected: unreviewable diffs and no text source.
