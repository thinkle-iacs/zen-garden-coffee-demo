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
