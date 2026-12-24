# Gemini media brief

For a Claude session on the author's Mac that can use Chrome, or for the author
working by hand. Goal: one character, one clinic, one style; photorealistic
anatomy; every clip 10 seconds.

## Cost rule

Use only the Gemini / Flow website signed in with the existing Google AI Pro
plan. Before each batch open Settings -> Usage Limits. When the allowance runs
out, stop and continue after the reset. Never press "Buy credits", "Upgrade" or
"Top up", and do not use the Gemini API or Vertex: they are billed separately.

## Order of work

Make images first (they cost far less), get the doctor's approval, then animate
the approved image so the anatomy and the character carry over.

### A. Photorealistic anatomy (new)

| File | Shows |
|---|---|
| `fs-about-anatomy` (jpg, mp4) | Normal right shoulder from the front, slowly fading to the thickened, inflamed capsule |
| `fs-stage-1` (jpg, mp4) | Pre-freezing: capsule still loose, lining mildly red |
| `fs-stage-2` (jpg, mp4) | Freezing: lining strongly inflamed, capsule starting to thicken |
| `fs-stage-3` (jpg, mp4) | Frozen: redness fading, capsule thick and tight, lower fold gone, arm lifts only part way |
| `fs-stage-4` (jpg, mp4) | Thawing: capsule loosening, lower fold returning, arm lifts higher |

Style block, paste first every time:

> Photorealistic medical 3D render of a right human shoulder, front view, skin
> semi-transparent. Natural ivory bone, soft tissue in true colour, plain light
> grey-blue background, soft studio light, 16:9, same camera in every shot. One
> humerus, one scapula, one clavicle, correct proportions. Joint capsule clearly
> visible around the ball and socket, with its loose fold hanging below the
> joint. No text, labels, arrows, instruments, blood or surgery.

Then one line from the table. For motion add: "Locked camera, 10 seconds, slow
smooth movement. The ball stays centred in the socket; the shoulder blade
rotates naturally as the arm lifts."

### B. Clips that must be replaced

| File | Problem now | Action to show |
|---|---|---|
| `fs-05-wall-slide.mp4` | A different man, and a Gemini mark in the corner | Forearm on the wall, slide up to a comfortable height, slide down, twice |
| `fs-14-loaded-carry.mp4` | He stands still | Walks tall across the room with a bag at his side |
| `fs-16-level2-everyday-reach.mp4` | Pulls an unclear object off the wall | Takes a folded towel from a shelf at head height and puts it back |
| `fs-selfcare-04-showering.mp4` | Showers in a T-shirt | Good arm washes his back with a long-handled sponge, sore arm hangs relaxed; sleeveless top |
| `fs-sleep-01-back-supported.mp4` | Sleeves change length | On his back, pillow under the sore forearm |
| `fs-sleep-02-side-lying-pillow.mp4` | Sleeves change length | On the good side, sore arm resting forward on a pillow |
| `fs-sleep-04-night-waking-mobility.mp4` | Sleeves change length, barely moves | Leans on the bedside table and lets the sore arm swing gently |

### C. Clips that do not exist yet

| File | Action to show |
|---|---|
| `fs-17-level3-load.mp4` | Lifts a light box from the counter and carries it close to his body |
| `fs-18-level4-return-to-life.mp4` | Hangs a shirt on a rail at head height |

### D. Same-character picture

`fs-about-hero.jpg` shows a woman. Redraw it with the same man, reaching for a
shelf and stopping with a hand on his sore shoulder.

Style block for B, C and D. Upload the matching still from `media/` as the
reference or first frame every time:

> Same man as the reference image: Thai, about 50, short black hair, teal
> T-shirt, navy trousers, light grey shoes. Same clean flat medical illustration
> with thin dark outlines, same pale grey clinic. Locked camera, 16:9, 10
> seconds, slow and calm. Clothes, hands and objects do not change. Ends in the
> same pose it starts in. No text or logo.

Sleep clips: long-sleeved light grey pyjamas from first frame to last.

## Check every result before using it

- Watch frame by frame: elbow and shoulder never bend the wrong way, no extra
  fingers or limbs, objects do not appear, vanish or split.
- The movement matches the exercise text in `app.js`.
- The anatomy is approved by the doctor. Generated anatomy is often wrong in
  ways that look convincing.
- 16:9, 10 seconds, no sound needed. Target under 1.5 MB (H.264, yuv420p,
  faststart).

## Installing

1. Same filename into `media/`. It replaces the old file; keep no copies.
2. The About tab already has places for the stage and anatomy files; they
   appear as soon as the files are in `media/`.
3. Website (`aoenotebook-hue/rueortho`, easyortho.org): clips go to
   `public/media/frozen-shoulder/`, pictures to
   `src/assets/conditions/frozen-shoulder/`, under the names already used there.
   Rebuild the posters with `scripts/make-video-posters.mjs`, check that each
   `description` still matches its clip in Thai and English, and follow that
   repo's `CLAUDE.md`.
4. After both are live, delete the raw downloads from the Mac.
