# Paper-airplane screencast demo

Tom's original work is saved in commit `80d0055` on `codex/screencast-new-design`. The first layering pass is `5a73831`; the current revision incorporates Tom's framing, fan, landing and whimsy feedback from 2026-11-30. Preview with `npm start`, then open `http://localhost:5500/#style3.css`.

## Layer map

| Existing HTML hook | Illustration layer | Source |
| --- | --- | --- |
| `h1::before` | Back hand | `assets/flight/back-hand.png` |
| `h2::before` | Far wing and plane keel | Original `plane.png`, clipped in CSS |
| `header::before` | Foreground thumb | Original `launch-hand.png`, clipped and feathered in CSS |
| `h2::after` | Near wing | Original `plane.png`, clipped in CSS |

All four layers share the same pinch point. Registered CSS custom properties on `body` animate the launch once and pass its coordinates to each layer. The thumb rotates around its base; the near wing flexes at release and in the fan's gust.

The wrist's cut edge stays offscreen during the throw. `h1::after` is once again Tom's original inline “(scroll right)” cue with its original margin and type size.

## Scroll choreography

- **0–168px:** pull back, still gripping the plane. The pullback distance shrinks on narrow screens.
- **168–600px:** throw forward; thumb opens between 430 and 600px.
- **600–1400px:** hand leaves the shot; the plane continues on its own.
- **Approaching the fan:** the plane descends toward the low fan outlet. This uses the explanation heading's named horizontal view timeline, rather than a fixed percentage of total page length.
- **Passing the fan:** its up/right-facing head blows the plane upward; brief banking and wing flex suggest buffeting. The rotor turns in the tilted head rather than rotating the whole projected ellipse.
- **Final quarter:** the plane descends from its post-gust height and settles level at the viewport bottom, about 16px above the lower edge. It holds that position for the last part of the scroll.

Flower patches remain attached to the preamble and requirements headings. A rendering filter removes the generated flower PNG's low-opacity white rectangular backdrop. The image itself is preserved.

Other text-linked details:

- A little eraser and pencil scribbles beside **“We must clear the mind of the past.”** The illustration shifts gently as that sentence passes.
- A penciled wooden ruler beneath **“Rules of the Garden.”** It rocks slightly as its heading passes.

Flowers sway, the fan turns and the eraser/ruler move only with scrolling. Scrolling back reverses the choreography. There are no clock-driven animations.

## Useful adjustments while recording

Search `style3.css` for `--hand-size`, `--launch-left`, `--launch-top`, `--throw-distance`, `--fan-size`, `--approach-y`, `--gust-height` and `--landing-y`. These control assembly framing and flight heights. `approach-fan` and `fan-buffet` use `--fan-scene`; their `animation-range` values control when the dip and gust happen relative to the fan heading. `landing` uses the root scroll timeline.

All illustration layers ignore pointer events; links render above them. This pass changes no HTML, JavaScript, npm dependencies or build setup. The project uses plain static HTML/CSS; the existing Google font falls back to sans-serif when unavailable.

Reduced-motion and browsers without scroll-timeline support get a static gripping pose and static scenery. For the moving screencast, use a browser supporting CSS scroll-driven animations with reduced motion off.

## Verification

The original 2026-11-29 checks are superseded by this revision's checks. Instructor review and screencast rehearsal are still pending. Chromium is the browser tested; Firefox/Safari have not been tested. Direct file opening was not tested because browser automation blocks file URLs. Static-server preview was used instead.

Artwork provenance and exact generation prompts: [assets/flight/ARTWORK.md](assets/flight/ARTWORK.md).

### 2026-11-30 revision checks

- Chromium: 112 sampled poses across 1440×900, 1440×500, 1440×320, 900×600, 700×844, 390×844, 390×420 and 320×568. Checked launch/pullback/release, positions relative to the fan, later flight and landing. The sampled visible-plane silhouette stayed within the viewport and below the top text track. This geometry check does not certify a complete responsive typography design.
- Both cut-edge endpoints of the wrist remained left of the viewport throughout the sampled throw positions. Landing gaps measured 15.6–15.9px across all eight windows.
- Visually reviewed screenshots of the original-position scroll cue, cropped arm, flowers without their rectangle, low fan approach, upward buffet, eraser, ruler and bottom landing.
- With View All Designs expanded to 25 entries (about 40,674px total track), the fan's gust progress stayed unchanged at the same positions relative to its heading. Landing still completed at the end.
- Reduced-motion emulation produced zero active animations. Final browser console had no errors or warnings.
- References for the named section timeline: [timeline-scope](https://developer.mozilla.org/en-US/docs/Web/CSS/timeline-scope), [view-timeline](https://developer.mozilla.org/en-US/docs/Web/CSS/view-timeline).
