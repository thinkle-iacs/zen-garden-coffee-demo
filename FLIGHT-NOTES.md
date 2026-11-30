# Paper-airplane screencast demo

Tom's original work is saved in commit `80d0055` on `codex/screencast-new-design`. The first layering pass is `5a73831`; the current revision incorporates Tom's framing, fan, landing and whimsy feedback from 2026-11-30. Preview with `npm start`, then open `http://localhost:5500/#style3.css`.

## Layer map

| Existing HTML hook | Illustration layer | Source |
| --- | --- | --- |
| `h1::before` | Back hand | `assets/flight/back-hand.png` |
| `#zen-resources::before` | Far wing and plane keel | Original `plane.png`, clipped in CSS |
| `header::before` | Foreground thumb | Original `launch-hand.png`, clipped and feathered in CSS |
| `#zen-resources::after` | Near wing | Original `plane.png`, clipped in CSS |
| `#design-archives h3::after` | Parked plane, revealed at touchdown | Original `plane.png`, complete sprite |

All four layers share the same pinch point. Registered CSS custom properties on `body` animate the launch once and pass its coordinates to each layer. The thumb rotates around its base; the near wing flexes at release and in the fan's gust.

Flight uses two fixed Resources pseudo-elements. At touchdown these hide and a complete plane sprite already positioned relative to the Archives heading becomes visible. The parked copy slides locally and remains attached to that heading; no `anchor()` function or animated positioning-mode switch is used.

The wrist's cut edge stays offscreen during the throw. `h1::after` is once again Tom's original inline “(scroll right)” cue with its original margin and type size.

## Scroll choreography

- **0–168px:** pull back, still gripping the plane. The pullback distance shrinks on narrow screens.
- **168–600px:** throw forward; thumb opens between 430 and 600px.
- **600–1400px:** hand leaves the shot; the plane continues on its own.
- **Approaching the fan:** the plane descends toward the fan. The approach low point and lift are shifted 150px later, so it passes farther to the right before rising. This uses the explanation heading's named horizontal view timeline, rather than a fixed percentage of total page length.
- **Passing the fan:** its up/right-facing head blows the plane upward; brief banking and wing flex suggest buffeting. The rotor turns in the tilted head rather than rotating the whole projected ellipse.
- **After the fan:** a gentle 14,000px glide replaces the steep final descent. Vertical travel is capped at the desk level.
- **Approaching Archives:** the plane touches down about 16px above the lower edge, just before the single reference-book stack. The parked sprite has its own desk-height top position relative to the Archives heading and no flight transform.
- **Skid:** the visible plane hands off from the fixed flight layers to the local parked sprite. Over 70–160px of desk travel it slows to a halt; the quadratic remaining-distance curve gives a steadily decreasing speed in page coordinates.
- **Stopped:** its document position remains constant beside the books. Further scrolling carries it off the left side. Both landing and skid use the Archives timeline, so expanding the design menu moves the landing scene with its books.

One flower patch is attached to the preamble heading. Every scene prop appears once; do not repeat flowers, books or other props elsewhere. A rendering filter removes the generated flower PNG's low-opacity white rectangular backdrop. The image itself is preserved.

Text-linked desk details:

- A sage pencil bin near the opening explanation. The pencils lean outward against the left and right rim; their lower shafts continue behind the cup wall.
- A little eraser and pencil scribbles beside **“We must clear the mind of the past.”** The illustration shifts gently as that sentence passes.
- A penciled wooden ruler beneath **“Rules of the Garden.”** It rocks slightly as its heading passes.
- A shallow cell organizer under the literal **`<table>`** reference, holding paperclips, rubber bands, binder clips, pins, buttons and notes.
- A framed gallery beneath **“radically different designs”**: original miniature homages to Van Gogh, Warhol, Duchamp and Rothko, in the same pencil/paper rendering style.
- A folding paper fan and pebbles beneath **“find the way to web enlightenment.”**
- An open floor sketchbook with three visibly different layout studies, including this airplane design under **“Create 3 unique designs.”**
- A gold star desk award on a wooden base beneath **Honors requirements**.
- One reference-book stack beneath **Archives**. The plane stops just short of it; Resources has no second stack.

Flowers sway, the fan turns and the eraser/ruler move only with scrolling. Scrolling back reverses the choreography. There are no clock-driven animations.

## Clearance controls

In the main `body` variables:

```css
--fan-lift-offset: 350px; /* Tom's timing: larger lifts later */
--fan-clearance: 60px;   /* larger keeps the approach HIGHER above the fan */
--trophy-clearance: 40px; /* larger holds the plane HIGHER above the award */
```

The clearance values are additional spacing controls, not exact pixel gaps between the irregular illustrations. Fan clearance subtracts from the approach's downward travel. A separate Honors view timeline holds the glide above the trophy until the plane's tail has cleared it, then releases the ceiling gradually. Changing the fan control does not move the trophy. The award scales with available window height so short windows have room for the plane above it.

## Useful adjustments while recording

Search `style3.css` for `--hand-size`, `--launch-left`, `--launch-top`, `--throw-distance`, `--fan-size`, `--approach-y`, `--gust-height`, `--landing-y`, `--rest-top`, `--glide-distance`, `--skid-distance` and `--book-gap`. These control assembly framing and flight heights. `approach-fan` and `fan-buffet` use `--fan-scene`; their `animation-range` values control when the dip and gust happen relative to the fan heading. `landing`, `park-plane` and `skid` use `--desk-end`, the Archives heading timeline. `--skid-start` computes the touchdown point from the plane width, cruise position, desired book gap and skid distance. The parked sprite uses ordinary absolute positioning relative to the Archives heading; its local left offset is the book gap plus the remaining skid distance.

All illustration layers ignore pointer events; links render above them. This pass changes no HTML, JavaScript, npm dependencies or build setup. The project uses plain static HTML/CSS; the existing Google font falls back to sans-serif when unavailable.

Reduced-motion and browsers without scroll-timeline support get a static gripping pose and static scenery. For the moving screencast, use a browser supporting CSS scroll-driven animations with reduced motion off.

## Verification

The original 2026-11-29 checks are superseded by this revision's checks. Instructor review and screencast rehearsal are still pending. Chromium is the browser tested; Firefox/Safari have not been tested. Direct file opening was not tested because browser automation blocks file URLs. Static-server preview was used instead.

Artwork provenance and exact generation prompts: [assets/flight/ARTWORK.md](assets/flight/ARTWORK.md).

### Latest 2026-11-30 revision checks

- Chromium: swept the fan-to-skid path in 90px scroll increments at 1440×900, 1440×600, 1440×320, 900×600, 390×844 and 390×420. Checked **2,272 actual rendered layer boxes** through Chrome's DOM API, including the wing, rather than only reconstructing positions from CSS variables. No box crossed below the viewport or above its top during that sweep. Leftward exit after landing is intentional.
- Visually reviewed screenshots of the pencil-to-rim contacts, later fan encounter, middle of the long glide, touchdown and stopped plane beside the books.
- Expanded-menu check: after stopping, the actual plane box stayed at document x ≈37,408.6px as scroll moved from 37,156 to 39,234px. Its rendered box remained within y ≈784.7–897.0 in a 900px-high window; it exited to the left.
- Computed-style audit: exactly one flower patch, book stack, pencil cup, award, ruler and eraser are generated.
- Reduced-motion emulation produced zero active animations. Final browser console had zero errors/warnings.
- The earlier report of the plane disappearing below the screen was not reproduced in Chromium before these corrections. The steep 1,200px landing descent was confirmed and replaced; the resting sprite now has an explicit desk-height position independent of the flight transform.
- WebKit launch did not complete and was canceled. This is Chromium verification, not Safari verification. Instructor review remains pending.
- References: [timeline-scope](https://developer.mozilla.org/en-US/docs/Web/CSS/timeline-scope), [view-timeline](https://developer.mozilla.org/en-US/docs/Web/CSS/view-timeline), [CSS anchor()](https://developer.mozilla.org/en-US/docs/Web/CSS/anchor).

### Clearance follow-up, 2026-11-30

Preserved Tom's `350px` timing and reformatted CSS in a separate checkpoint before adding the controls. Chromium rendered-box sweeps at 1440×900, 1440×600, 900×600 and 390×844 showed positive fan and trophy gaps whenever their horizontal bounds overlapped: roughly 25–36px above the full fan sprite box and 68px above the full trophy sprite box. A targeted 1440×320 follow-up also showed positive gaps (about 2px and 68px) and no vertical offscreen positions. These boxes include transparent margins; the visible artwork has additional clearance. Visually reviewed desktop fan/trophy passages and the post-award glide. Instructor visual tuning remains pending.

### Local parked-layer follow-up, 2026-11-30

The reported all-at-once disappearance was not reproduced in the existing Chromium renderer at the supplied screenshot's approximate viewport/scroll coordinates, although a partial plane should still be visible there. To remove the fragile handoff path, the flight layers now remain fixed for their entire lifetime and fade out discretely when a separate, Archives-local parked sprite is revealed. There is no CSS anchor lookup or switch from fixed to absolute on the flying elements.

Verification checks the painted result, not only geometry: 46 screenshots at 1414×886 CSS pixels, at both 1× and 2× device pixel ratios, across 1px touchdown steps and 10px steps around the screenshot's apparent disappearance point. All samples contained the expected cream-colored plane pixels. The stopped sprite's document coordinates had zero drift in both scale runs. Reviewed later frames showing the remaining tip leaving the left edge gradually. The local line-box compensation places the parked sprite within about 1–2px vertically of the flying sprite at touchdown. Other browser engines remain unverified.

Four new scene assets were visually reviewed and XML-validated. Each new scene is generated by one matching CSS hook. Original HTML and JavaScript remain unchanged.

Final scene checks: with View All Designs expanded to 25 entries, the parked plane remains painted at the screenshot's relative scroll position; flight opacity is 0 and parked opacity is 1. All four new SVGs loaded successfully. Reduced-motion mode reports zero active animations; the final browser console has no errors/warnings.

### Link treatment, 2026-11-30

Links use bold deep-green ink, changing to warm brown on hover/focus. A 180ms left-to-right underline uses `background-size`, so it does not shift text. Keyboard focus adds a visible outline. Touch devices get a resting underline, and reduced-motion mode removes the transition. Design links remain 24px/800 weight; author links and “by” credits are 20.4px with author weight 500 and a quieter warm-gray color.

Chromium checks: underline progressed from 0% through about 64% to 100%; keyboard Tab/Shift+Tab produced the underline and focus outline; reduced-motion transition duration was 0s. Visually reviewed the design/author hierarchy and the updated airplane study in the sketchbook.

### Closing credit and background continuation, 2026-11-30

The instructor-provided postscript follows all existing content through `.page-wrapper::after`, with the corrected phrase “working in concert with GPT-6.1 from OpenAI.” It uses the existing horizontal reading track and does not change HTML or row height.

The daylight-to-night gradient retains its 34,900px span. Solid black continues after it; the vertical white reading-band gradient repeats horizontally as a 1px-wide tile. This avoids a white reset or vertical stripe when the design list or closing credit extends the document. Expanded-menu pixel checks on either side of the old cutoff were identical at y=80, 400, 700 and 850; the expanded tail is black below the reading band. Reviewed normal and expanded closing-credit screenshots.
