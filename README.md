# Nonon | 3D-to-2D animation pipeline handoff

26 December 2026 · Start here

Use the supplied, rigged Nonon character as a fixed test model to design and validate a repeatable workflow from 3D actions to aligned 2D animation frames and sprite sheets. The workflow must eventually handle thousands of captures across many variations of this character.

**The final pixel-art process is undecided.** Preserve clean source renders, timing and registration so different approaches can be tested on identical inputs. Manual redrawing, assisted cleanup and automated conversion are possibilities. None has been selected. A successful capture or downsample is not a finished pixel-art frame.

## Start with the correct files

The portable ZIP contains the following files alongside this note. If working from this note alone, retrieve the exact filenames from the user's saved files.

| File | Role |
|---|---|
| [Nonon-Studio-Shoes.blend](https://chatgpt.com/library?file_id=libfile_fde3_f-fc68ab7419a0819193d4d2098853ac5d_91bd029181608191972652652d49e312&account_id=personal) | **Working project.** Editable character, packed textures, ten cameras, lights, actions and embedded capture.py, jobs.json, production.json and README.md. |
| [Nonon_Hero-Shoes.blend](https://chatgpt.com/library?file_id=libfile_fde3_f-3ab631bb0fcc8191a702a4bb5037a296_91bd029181608191972652652d49e312&account_id=personal) | Corrected character source. Keep a clean copy. |
| [Nonon-South-Fixed.png](https://chatgpt.com/library?file_id=libfile_fde3_f-9a1b82ba79548191b5448562f73142e2_91bd029181608191972652652d49e312&account_id=personal) | Current South framing, colors and resting stance. |
| [Shoes-Front.png](https://chatgpt.com/library?file_id=libfile_fde3_f-c9b475da76808191897c1df574a210e3_91bd029181608191972652652d49e312&account_id=personal) | Close-up for checking the toe details. |
| pilot.json and example.json | Proposed small test and exported production example. |

Older Studio packages predate the shoe correction. The files named Centered still contain overlapping green spheres. The FBX lacks the body base-color texture. Do not start from those versions. Work on copies and preserve the original Blender 4.5 source for recovery. The corrected projects were saved with Blender 4.3.2.

## Established visual preferences

- Preserve the model's proportions, pose and asymmetry. Keep the brown bear hood, red beacon, lighter and teal tape, black oval eyes, white shirt, purple shorts, green cuffs and pink shoes. Each shoe has **one** centered green bauble sculpted into the toe. Never add a sphere over it. Render each direction independently so the lighter stays on the correct side.
- The intended game has a fixed oblique, 640 × 480 pixel-art world with 16-unit tiles. EarthBound (1994) is the aesthetic reference. Judge readability against the user's environment at gameplay scale. Favor economical clusters, clear silhouettes, limited flat shades and crisp pixel edges in the eventual art. Outline treatment remains flexible.
- The design target is 32 × 64 logical pixels. The user wants that space available for the artwork. Do not spend the art budget on empty margins or optional outlines. Keep this distinction separate from the current capture canvas, which includes safety margins. Preserve registration during animation.
- Use deterministic Blender rendering for source frames. Preserve packed materials and neutral lighting. Avoid cast shadows, ambient effects, generative reinterpretation and automatic stylization at capture time. Confirm before producing new images or test renders. Inspect actual results visually before reporting success.

## Projection and registration

World axes are X east, Y north, Z up. Screen Y increases downward. Rotate about the vertical axis first. Apply the projection, scale and anchor in that order.

| Camera IDs in job files | Projection in logical world units |
|---|---|
| S, SE, E, NE, N, NW, W, SW | screenX = X + 0.5Y, screenY = −Z − 0.5Y |
| E_profile, W_profile | screenX = X, screenY = −Z − 0.5Y |

Use **S, SE, E_profile, NE, N, NW, W_profile, SW** for the current eight-view set. S faces −Y. Headings advance in 45° increments. East and West must read as exact right and left profiles. The original E and W remain available for comparison. No changes were agreed for the other six. A 16-unit north edge in the environment goes 8 pixels right and 8 up.

Use the embedded script. F12 alone returns intermediate film. The script applies a per-camera affine transform to the orthographic render and rotates the lights consistently. A conventional elevated camera alone gives different geometry.

- Default scale is 40.9 logical pixels per Blender unit. Fixed ground pivot between the feet maps to (16, 58) from the top left, or (256, 928) at 16×.
- The script emits transparent 512 × 1024 PNG references and 32 × 64 area-averaged previews. Never auto-fit or recenter each frame. Keep intentional root movement visible. Decide separately how the game will consume root motion.
- Cycles CPU, 48 samples, seed 19, Standard color, no motion blur, denoising or indirect bounces. The body shader bypasses its AO mix. Keep the embedded settings as the baseline.

## Run on Linux

Blender's Python needs NumPy and Pillow. Use the extracted folder as the working directory. These first two commands only count jobs and evaluate geometry.

```bash
blender -b -Y Nonon-Studio-Shoes.blend --python-exit-code 1 --python-text capture.py -- --jobs pilot.json --dry-run
blender -b -Y Nonon-Studio-Shoes.blend --python-exit-code 1 --python-text capture.py -- --jobs pilot.json --out pilot --pad 20 2 --preflight
```

After image confirmation, repeat the second command without --preflight to render. Repeat unchanged to resume. Completed PNG pairs are checked against saved hashes. Changed inputs or settings need a fresh output directory. Without --jobs, the embedded default captures REST in all ten views. REST is the standing reference. Idle is an animated clip.

Jobs specify unique names, exact actions, inclusive [first, last, step] and optional views, hide or hide_collections. Named actions disable armature NLA. Use SCENE for a saved layered setup with pose mode and tracks configured. For different costumes, save project variants preserving camera and rig names. Use disjoint --shard 0/2 and --shard 1/2 for two workers on identical inputs.

**Clipping matters.** A geometry preflight of example.json on the corrected project flagged 1,634 of 5,320 captures at default framing. All measured bounds fit with --pad 20 2, producing 72 × 68 logical frames, anchor (36, 60), and 1152 × 1088 references. Padding preserves scale. This is a working canvas, not a decision about final sprite size. Inspect extreme poses and edges.log. The preflight does not test shading, filtering or temporal quality. The 5,320 captures were counted and measured, not rendered in full.

## Proposed first milestone

1. Run pilot.json first. It covers eight resting views, a short walk sample across three angles, a matching accessory variation and the wide wave at frame 24. Check registration against the South reference after accounting for padding.
2. Build a reversible sheet packer from the exported PNG sequences. The current script stops at individual frames and metadata. Start with fixed cells, explicit direction order and chronological frames. Record source project, variant, clip, direction, frame index, timing, cell rectangle, pivot, padding and scale. Preserve both the references and the previews.
3. Unpack and compare each frame to its input. Review playback at native size and nearest-neighbor enlargement. Check foot sliding, clipping, silhouette flicker, left/right accessories, shoe overlap and the loop seam. Check a full cycle before scaling up. Verify that restarting an interrupted batch reproduces the intended sequence.
4. Present findings and unresolved choices. Agree on frame cadence, loop endpoints, root motion, sheet layout and treatment of oversized gestures before committing to a large run. Compare pixel-art methods later on the same short sequence, with attention to motion coherence, readability, artist effort and repeatability across variants.

Keep communication concise. Report what was measured, what was rendered and what was visually inspected separately. Avoid claiming a design decision from a test setting.
