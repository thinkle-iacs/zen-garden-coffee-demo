# Paper-airplane screencast demo

Tom's original work is saved in commit `80d0055` on `codex/screencast-new-design`. The first layering pass is `5a73831`; the current revision incorporates Tom's framing, fan, landing and whimsy feedback from 2026-11-30. Preview with `npm start`, then open `http://localhost:5500/#style3.css`.

## Layer map

| Existing HTML hook | Illustration layer | Source |
| --- | --- | --- |
| `h1::before` | Back hand | `assets/flight/back-hand.png` |
| `#zen-resources::before` | Far wing and plane keel | Original `plane.png`, clipped in CSS |
| `header::before` | Foreground thumb | Original `launch-hand.png`, clipped and feathered in CSS |
| `#zen-resources::after` | Near wing | Original `plane.png`, clipped in CSS |

All four layers share the same pinch point. Registered CSS custom properties on `body` animate the launch once and pass its coordinates to each layer. The thumb rotates around its base; the near wing flexes at release and in the fan's gust.

The plane layers use Resources hooks because their book anchor must precede them in the DOM for CSS anchor positioning. Their screen position during launch is still shared with the hand.

The wrist's cut edge stays offscreen during the throw. `h1::after` is once again Tom's original inline “(scroll right)” cue with its original margin and type size.

## Scroll choreography

- **0–168px:** pull back, still gripping the plane. The pullback distance shrinks on narrow screens.
- **168–600px:** throw forward; thumb opens between 430 and 600px.
- **600–1400px:** hand leaves the shot; the plane continues on its own.
- **Approaching the fan:** the plane descends toward the fan, about one plane-height above the previous approach. This uses the explanation heading's named horizontal view timeline, rather than a fixed percentage of total page length.
- **Passing the fan:** its up/right-facing head blows the plane upward; brief banking and wing flex suggest buffeting. The rotor turns in the tilted head rather than rotating the whole projected ellipse.
- **Approaching Archives:** the plane descends and touches down about 16px above the lower edge, just before the reference-book stacks.
- **Skid:** the plane switches from viewport-fixed flight to absolute page positioning without a jump. Over 70–160px of desk travel it slows to a halt; the quadratic remaining-distance curve gives a steadily decreasing speed in page coordinates.
- **Stopped:** its document position remains constant beside the books. Further scrolling carries it off the left side. Both landing and skid use the Archives timeline, so expanding the design menu moves the landing scene with its books.

Flower patches remain attached to the preamble and requirements headings. A rendering filter removes the generated flower PNG's low-opacity white rectangular backdrop. The image itself is preserved.

Text-linked desk details:

- A sage pencil bin full of colored pencils near the opening explanation.
- A little eraser and pencil scribbles beside **“We must clear the mind of the past.”** The illustration shifts gently as that sentence passes.
- A penciled wooden ruler beneath **“Rules of the Garden.”** It rocks slightly as its heading passes.
- A gold star desk award on a wooden base beneath **Honors requirements**.
- Reference-book stacks beneath **Archives** and **Resources**. The plane stops just short of the Archives stack.

Flowers sway, the fan turns and the eraser/ruler move only with scrolling. Scrolling back reverses the choreography. There are no clock-driven animations.

## Useful adjustments while recording

Search `style3.css` for `--hand-size`, `--launch-left`, `--launch-top`, `--throw-distance`, `--fan-size`, `--approach-y`, `--gust-height`, `--landing-y`, `--skid-distance` and `--book-gap`. These control assembly framing and flight heights. `approach-fan` and `fan-buffet` use `--fan-scene`; their `animation-range` values control when the dip and gust happen relative to the fan heading. `landing`, `park-plane` and `skid` use `--desk-end`, the Archives heading timeline. `--skid-start` computes the touchdown point from the plane width, cruise position, desired book gap and skid distance. CSS `anchor()` locates the stopping point relative to the Archives heading. Browsers without anchor positioning retain a viewport-fixed bottom landing.

All illustration layers ignore pointer events; links render above them. This pass changes no HTML, JavaScript, npm dependencies or build setup. The project uses plain static HTML/CSS; the existing Google font falls back to sans-serif when unavailable.

Reduced-motion and browsers without scroll-timeline support get a static gripping pose and static scenery. For the moving screencast, use a browser supporting CSS scroll-driven animations with reduced motion off.

## Verification

The original 2026-11-29 checks are superseded by this revision's checks. Instructor review and screencast rehearsal are still pending. Chromium is the browser tested; Firefox/Safari have not been tested. Direct file opening was not tested because browser automation blocks file URLs. Static-server preview was used instead.

Artwork provenance and exact generation prompts: [assets/flight/ARTWORK.md](assets/flight/ARTWORK.md).

### Latest 2026-11-30 revision checks

- Chromium: 128 sampled poses across 1440×900, 1440×500, 1440×320, 900×600, 700×844, 390×844, 390×420 and 320×568. Flight silhouettes stayed inside the viewport before touchdown. Post-landing leftward exit is intentional.
- Landing gaps measured 15.6–15.9px. After the skid, document-coordinate drift was zero in all eight windows, and the plane was fully off the left edge by the end.
- Measured world positions during the desktop skid advanced by progressively smaller amounts before stopping; for example, approximately 28,523 → 28,592 → 28,642 → 28,672 → 28,682px. This verifies deceleration relative to the page rather than a plane that remains stuck to the viewport.
- Visually checked the higher fan approach, pencil cup, Honors award, touchdown, stopped plane beside the books, and its subsequent leftward exit. Instructor review is still pending.
- Reduced-motion emulation produced zero active animations.
- References: [timeline-scope](https://developer.mozilla.org/en-US/docs/Web/CSS/timeline-scope), [view-timeline](https://developer.mozilla.org/en-US/docs/Web/CSS/view-timeline), [CSS anchor()](https://developer.mozilla.org/en-US/docs/Web/CSS/anchor).
- Expanded-menu check: 25 design entries moved the Archives anchor to about 37,778px. Touchdown and skid followed it; the stopped plane stayed at about 37,409px in document coordinates through the remaining scroll.
- All three new SVG props loaded successfully. Final browser console had zero errors/warnings; all flight SVGs parse as XML.
