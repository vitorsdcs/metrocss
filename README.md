# Metro CSS

A pure static HTML/CSS recreation of a historical Sao Paulo metropolitan rail network map.

The goal of this project is CSS art: a fixed-size, pixel-positioned transit map drawn with HTML list elements and CSS. There is no SVG, JavaScript, build system, package manager, or responsive layout in scope.

## Current Goal

Finish the historical network snapshot already represented in the project before considering any current-day network updates.

The target output is a single static HTML/CSS page that visually matches the chosen historical reference map as closely as possible, ideally pixel-for-pixel.

## How to View

Open [mapametrospcss.html](mapametrospcss.html) directly in a browser.

No install or build step is required.

## Project Structure

- `mapametrospcss.html`: the map markup and station labels.
- `css/reset.css`: browser reset.
- `css/styles.css`: shared canvas, station, route, label, and rotation styles.
- `css/*.css`: per-line positioning and route color rules.

Each transit line is represented by a `<ul>` inside `#mapa`. Each station or route segment is an absolutely positioned `<li>` with a unique id.

## Roadmap

### Milestone 1: Static Map Foundation

Status: completed

Establish the fixed-size HTML/CSS canvas, shared station styles, route segment styles, typography, colors, and per-line CSS structure.

### Milestone 2: Core Metro Line Layout

Status: mostly completed

Lay out the primary Metro lines in the historical snapshot: Azul, Verde, Vermelha, Amarela, Lilas, and early Prata.

### Milestone 3: Remaining Rail and Service Layout

Status: partially completed

Finish the CPTM, express, ORCA, and ABD services by positioning all remaining station dots and labels on the existing route paths.

### Milestone 4: Pixel-Matching Pass

Status: not started

Compare the rendered HTML/CSS against the historical reference image and tune geometry, spacing, line thickness, station placement, labels, intersections, and overlaps until the result closely matches the reference.

### Milestone 5: Static Artifact Finalization

Status: not started

Fix HTML validity issues, clean up CSS where needed, add reference/source notes, and produce the final single-page static map.

## Known State

The route geometry is much further along than the station placement. Many non-Metro station elements exist in the HTML but still need individual `left` and `top` positioning rules.

## Working Principles

- Preserve the fixed-size CSS-art approach.
- Match the selected historical reference map before adding new network content.
- Prefer small, explicit CSS positioning changes over broad refactors.
- Verify changes visually against a rendered screenshot.
