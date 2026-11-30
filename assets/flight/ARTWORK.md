# Paper-airplane scene artwork

Created for Tom's teacher screencast demo on 2026-11-29 using the built-in OpenAI image-generation tool. The original root `launch-hand.png` and `plane.png` are unchanged. Tom supplied those originals; their earlier creation/source history has not been independently established here.

- `back-hand.png`: generated edit of the original hand, with the foreground thumb removed and hidden palm filled. Same 1774 × 887 canvas as the original.
- `flowers.png`: generated transparent meadow illustration, 2172 × 724.
- `fan-frame.png`: generated transparent fan housing, 1254 × 1254.
- `fan-rotor.svg`: drawn by Codex in native SVG after image generation hit its usage limit. Three repeated curved blade paths, pencil-colored outlines, watercolor colors and a procedural grain filter. No additional image-generation/API call was used for this asset.

The foreground thumb is clipped from the original hand **in CSS**. The near wing is clipped from the original plane in CSS. Those layers retain the original image coordinates rather than using newly generated versions that might shift the grip. Both source PNGs remain available for further editing.

## Final prompts used

### Back hand

> Use case: precise-object-edit. Asset type: separate back-hand animation layer for a CSS illustration. Input image 1 is the edit target. Preserve its wide 2:1 canvas, exact wrist position, exact scale and placement, watercolor and colored-pencil texture, peach skin, outlined fingers. Remove ONLY the foreground thumb (the large diagonal digit crossing the palm from lower middle toward upper right, with a visible thumbnail). Fill the hidden palm beneath that thumb naturally. Keep the upper pointing index finger, all curled lower fingers and entire arm unchanged. This back-hand layer will be placed behind the ORIGINAL clipped thumb image in the exact original coordinates. No paper airplane, no other objects, no text. Genuine transparent background. Do not reframe, recenter or zoom.

### Meadow

> Use case: illustration-story. Asset: small transparent flower-patch sprite for the same illustrated paper-airplane world as the reference artwork. References are STYLE ONLY: match their warm watercolor washes, visible paper grain and loose dark colored-pencil contours. Draw one low, wide patch of meadow flowers: tiny cream daisies, muted ochre and dusty pink wildflowers, sage green stems, a few loose grasses. Side view as a paper airplane flies above. Gentle irregular silhouette, airy gaps between stems. Wide 3:1 composition, transparent background everywhere between and around plants. No sky, no rectangular paper backdrop, no text, no airplane, no hand. Ground only a few light pencil strokes.

### Fan frame

> Use case: illustration-story. Asset: transparent animation sprite, vintage small desk fan FRAME ONLY, no blades. Style reference is the paper plane: same watercolor paper grain and dark hand-drawn pencil contours. Front view, straight-on circular empty fan housing at upper center, slim neck, little broad base. Muted sage green painted metal, warm cream accents, understated charming sketchbook illustration. Important: no grille bars crossing the opening, no rotor, no blades: the whole inner circle is transparent so a separate spinning rotor can be layered there using CSS. Circular housing should be centered at 50% canvas width and 34% canvas height, outer diameter 58% of canvas width. Whole upright fan fits within square canvas with modest margins. No perspective tilt, no text, no shadows outside fan, no scene, genuinely transparent background.

### Rotor (generation failed; SVG used instead)

> Use case: illustration-story. Asset: separate spinning rotor for the reference vintage fan. Reference is STYLE AND COLOR ONLY. Draw ONLY the detached three-bladed fan rotor, perfectly centered on square transparent canvas. Three rounded, swept propeller blades in muted sage green with cream circular center cap. Dark colored-pencil outlines, soft watercolor wash and subtle paper grain exactly matching the reference. Straight-on front view. Rotation axis exactly canvas center (50%,50%), tips all equally spaced from center, modest transparent margins, radial symmetry of three identical blades. No fan housing, no stem, no base, no grille, no shadow outside the rotor, no text, no background.

## 2026-11-30 corrections and text-linked details

Image generation remained at its usage limit. A request to clean the meadow was attempted with the prompt below and failed; no replacement PNG was produced and no API fallback was used.

> Edit target: the supplied watercolor flower patch. Remove the faint white rectangular backdrop and pale haze entirely. Preserve flower shapes, colors, pencil lines and placement. True clean transparency, alpha zero everywhere outside plants and between stems. Keep delicate flowers and grass. Do not add anything or change framing. This PNG is composited over dark gray and black so no white rectangle or paper halo may remain.

Instead, `alpha-clean.svg` is a non-destructive rendering filter used by the CSS. The original PNG has alpha values around 2–4/255 even in its white corners. The filter removes that faint canvas and remaps the retained plant opacity; it does not edit the PNG.

Codex drew these native SVG additions using the established sage/cream/pencil palette and procedural paper grain:

- `fan-side.svg`: replacement scene housing seen from the side, tilted up/right, with upward airflow strokes. The original generated `fan-frame.png` remains in the repo but is no longer displayed. The existing rotor is projected into the tilted front opening; rotation happens before projection.
- `eraser.svg`: pink eraser and pencil scribbles, attached to “We must clear the mind of the past.”
- `ruler.svg`: wooden ruler, attached to “Rules of the Garden.”

These are code-authored illustrations, not generated bitmap replacements. `fan-rotor.svg` also gained grayscale grain to remove the colored-noise speckles.

## Desk props added after the landing feedback

The requested office props extend the existing editable SVG illustration set. Codex authored these directly as vector artwork, using pencil-colored contours, muted watercolor colors and the same grayscale paper-grain filter. No image-generation request or API fallback was used for these assets.

- `pencil-cup.svg`: sage metal bin with six colored pencils, attached to the opening summary.
- `honors-award.svg`: faceted gold star on a small wooden desk base with an Honors plate, attached to the Honors heading.
- `books.svg`: horizontal reference-book stack with two leaning upright books and a ribbon bookmark; displayed once at Archives. The Archives heading also anchors the airplane's final stop.

### Rim contact correction

The six pencils in `pencil-cup.svg` now lean outward into the left/right inner rim instead of fanning inward through empty space. The SVG barrel lengths were extended so their lower ends remain behind the cup wall. This is a native vector edit by Codex, 2026-11-30. Each prop is displayed once; only the Archives book stack and the preamble flower patch remain.

## Additional text-linked scenes, 2026-11-30

Original vector illustrations authored by Codex to extend the editable SVG set, using the same muted color, pencil contour and paper-grain treatment. Each scene appears once:

- `sketchbook.svg`: one open sketchbook spread with three original layout studies (sidebar, card grid, and this horizontal airplane scene), under the three-design requirement.
- `organizer.svg`: a shallow two-by-three cell tray with small desk supplies, under the `<table>` reference.
- `framed-designs.svg`: one four-frame gallery of original miniature homages to Van Gogh's starry/cypress night, Warhol's soup-can/pop repetition, Duchamp's angular descending figure/staircase and Rothko's color fields. These are newly drawn vector interpretations, not embedded reproductions or downloaded artwork files.
- `zen-fan-stones.svg`: a folded paper fan and a small pebble arrangement, beneath the enlightenment sentence.

These assets use native vector code; no image-generation tool or API was used for this set.

### Sketchbook study 03 update

At Tom's request, the third study now depicts this design: a horizontal Zen Garden heading, cream paper airplane, dashed flight path, pencil cup and small fan. Codex edited the existing native SVG; the other two studies remain distinct.
