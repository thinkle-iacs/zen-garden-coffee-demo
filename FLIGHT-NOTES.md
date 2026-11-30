# Paper-airplane screencast demo

Tom's starting work is saved in commit `80d0055` on `codex/screencast-new-design`. This iteration builds on that checkpoint in `style3.css`. Preview with `npm start`, then open `http://localhost:5500/#style3.css`.

## Layer map

| Existing HTML hook | Illustration layer | Source |
| --- | --- | --- |
| `h1::before` | Back hand | `assets/flight/back-hand.png` |
| `h2::before` | Far wing and plane keel | Original `plane.png`, clipped in CSS |
| `h1::after` | Foreground thumb | Original `launch-hand.png`, clipped and feathered in CSS |
| `h2::after` | Near wing | Original `plane.png`, clipped in CSS |

All layers share the same pinch point. Registered CSS custom properties on `body` animate the launch once and pass its coordinates to each layer. The thumb rotates around its base; the near wing flexes briefly at release. Keeping original image coordinates avoids four independently scaled pictures sliding apart.

## Scroll choreography

- **0–168px:** pull back, still gripping the plane.
- **168–600px:** throw forward; thumb opens between 430 and 600px.
- **600–1400px:** hand falls out of the shot; plane continues on its own.
- **After 600px through the end:** the plane stays in the viewport while the text/world scrolls past. Gentle rises, dips and banking use the full actual scroll range, so an expanded design menu does not strand it.
- **530–1100px:** small near-wing flex; it returns to its original shape.

Flower patches are attached to the preamble and requirements headings. A fan is attached to the explanation heading. Flowers sway and the rotor turns from their own horizontal `view(x)` timelines: scrolling back reverses them, and stopping scrolling stops them. There are no clock-driven animations. The fan is scenery in this pass; it does not yet cause a separate localized gust in the flight path.

## Useful adjustments while recording

Search `style3.css` for `--hand-size`, `--launch-left`, `--launch-top`, `--throw-distance`, `--flight-rise`, and `--fan-size`. These control the assembly and scenery. The throw distance and rise reserve space in the viewport, including on short/narrow windows. Timing is in the `animation-range` lists. Change both plane clips together if you change the wing boundary.

All illustration layers ignore pointer events; links render above them. This pass changes no HTML, JavaScript, npm dependencies or build setup. Files can still be served as plain HTML/CSS or opened locally. The Google font is the existing external dependency, with a sans-serif fallback.

Reduced-motion and browsers without scroll-timeline support get a static launch pose and static scenery. For the moving screencast, use a browser supporting CSS scroll-driven animations with reduced motion off.

## Codex verification, 2026-11-29

- Chromium: inspected launch, opening grip, release, solo flight, flowers, fan and end-of-track screenshots.
- Measured the plane body's transformed canvas at 12 scroll positions in each of eight windows: 1440×900, 1440×500, 1440×320, 900×600, 700×844, 390×844, 390×420 and 320×568. All 96 checks kept the canvas within the viewport and below the top text track (70px). This is a geometry check, not a claim that the whole typographic design is responsive.
- The fan rotor changed from about 543° to 1213° to 1749° as its section passed through the viewport.
- Reduced-motion emulation produced zero active animations and the static gripping pose.
- View All Designs expanded the menu from 5 to 25 entries. The track expanded to about 40,086px; resources remained present beyond the expanded list.
- Final browser reload: no failed HTTP responses or console errors/warnings. All six illustration assets loaded successfully through the static server.
- Direct file opening was not tested: the browser automation tool blocks file URLs. No application code requires a server API or build step.
- Instructor's own review and screencast rehearsal are pending. Firefox/Safari were not tested. The thumb is a clipped raster joint, so its palm seam may warrant further illustration cleanup if you zoom in closely.

Artwork provenance and exact generation prompts: [assets/flight/ARTWORK.md](assets/flight/ARTWORK.md).
