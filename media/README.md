# Media files for the Frozen Shoulder Recovery app

**Upload a file into this `media/` folder under the name its topic expects
and it appears in the app. That is the whole procedure** — there is no list
to edit and no code to change. The page asks the server which
files are present and shows the ones that are there.

The name has to match exactly, including the `.jpg` or `.mp4` on the end. A
name that does not match is simply not found, and the topic shows its text
with no media.

A topic with nothing uploaded takes up no room at all — no placeholder, no
empty box — so you can upload in batches and the app still reads as a clean
list in the meantime.

Images are stills (16:9, JPEG). Videos are short clips (16:9, MP4/H.264).
Each topic can take an image, a video, or both, and each combination is
handled:

| Uploaded | What the patient sees |
|---|---|
| Image and video | The still, with a play badge over it; tapping plays the video |
| Video only | A plain panel with a play badge; tapping plays the video |
| Image only | Just the photo, with no play badge |
| Neither | Nothing — the topic shows text alone |

## Exercises tab — 18 topics, 36 files

| # | Topic | Image | Video |
|--:|---|---|---|
| 1 | Pendulum swing | `fs-01-pendulum.jpg` | `fs-01-pendulum.mp4` |
| 2 | Finger walk up the wall | `fs-02-finger-walk.jpg` | `fs-02-finger-walk.mp4` |
| 3 | Assisted outward rotation | `fs-03-assisted-external-rotation.jpg` | `fs-03-assisted-external-rotation.mp4` |
| 4 | Shoulder-blade setting | `fs-04-scapular-setting.jpg` | `fs-04-scapular-setting.mp4` |
| 5 | Wall slide | `fs-05-wall-slide.jpg` | `fs-05-wall-slide.mp4` |
| 6 | Assisted overhead reach | `fs-06-stick-assisted-elevation.jpg` | `fs-06-stick-assisted-elevation.mp4` |
| 7 | Outward rotation stretch | `fs-07-external-rotation-stretch.jpg` | `fs-07-external-rotation-stretch.mp4` |
| 8 | Cross-body stretch | `fs-08-cross-body-stretch.jpg` | `fs-08-cross-body-stretch.mp4` |
| 9 | Towel stretch behind the back | `fs-09-towel-internal-rotation.jpg` | `fs-09-towel-internal-rotation.mp4` |
| 10 | Band outward rotation | `fs-10-band-external-rotation.jpg` | `fs-10-band-external-rotation.mp4` |
| 11 | Band inward rotation | `fs-11-band-internal-rotation.jpg` | `fs-11-band-internal-rotation.mp4` |
| 12 | Band row | `fs-12-band-row.jpg` | `fs-12-band-row.mp4` |
| 13 | Light forward raise | `fs-13-light-forward-raise.jpg` | `fs-13-light-forward-raise.mp4` |
| 14 | Loaded carry | `fs-14-loaded-carry.jpg` | `fs-14-loaded-carry.mp4` |
| 15 | Level 1 — self-care | `fs-15-level1-self-care.jpg` | `fs-15-level1-self-care.mp4` |
| 16 | Level 2 — everyday reach | `fs-16-level2-everyday-reach.jpg` | `fs-16-level2-everyday-reach.mp4` |
| 17 | Level 3 — load | `fs-17-level3-load.jpg` | `fs-17-level3-load.mp4` |
| 18 | Level 4 — your life | `fs-18-level4-return-to-life.jpg` | `fs-18-level4-return-to-life.mp4` |

## Sleep tab — 4 topics, 8 files

| # | Topic | Image | Video |
|--:|---|---|---|
| 1 | On your back, arm supported | `fs-sleep-01-back-supported.jpg` | `fs-sleep-01-back-supported.mp4` |
| 2 | On the good side, hugging a pillow | `fs-sleep-02-side-lying-pillow.jpg` | `fs-sleep-02-side-lying-pillow.mp4` |
| 3 | Propped up | `fs-sleep-03-propped-upright.jpg` | `fs-sleep-03-propped-upright.mp4` |
| 4 | If stiffness wakes you | `fs-sleep-04-night-waking-mobility.jpg` | `fs-sleep-04-night-waking-mobility.mp4` |

## Self Care tab — 4 topics, 8 files

| # | Topic | Image | Video |
|--:|---|---|---|
| 1 | Ice or Heat | `fs-selfcare-01-ice-or-heat.jpg` | `fs-selfcare-01-ice-or-heat.mp4` |
| 2 | Keep Moving, Gently | `fs-selfcare-02-gentle-movement.jpg` | `fs-selfcare-02-gentle-movement.mp4` |
| 3 | Getting Dressed | `fs-selfcare-03-getting-dressed.jpg` | `fs-selfcare-03-getting-dressed.mp4` |
| 4 | Showering | `fs-selfcare-04-showering.jpg` | `fs-selfcare-04-showering.mp4` |

## Total

| Tab | Topics | Images | Videos |
|---|--:|--:|--:|
| Exercises | 18 | 18 | 18 |
| Sleep | 4 | 4 | 4 |
| Self Care | 4 | 4 | 4 |
| **All** | **26** | **26** | **26** |

**52 files in total.**

### Why an uploaded exercise file may not be on screen

The Exercises tab only lists the exercises for the stage the patient is
currently in, so a correctly uploaded file shows up only when that exercise
is being prescribed. Sleep and Self Care always show every topic. If a file
seems to be missing, check the stage before checking the filename.

The Sleep tab also carries a "do not lie on the painful shoulder" card. It is
a warning rather than a technique, so it has no media slot and needs no file.

### Fixed images (not part of the topic slots above)

These three are loaded by exact name from the app's code, so keep the names
as they are. Replacing a file with a new version under the same name is fine;
renaming or deleting one leaves a gap on the page.

| File | Where it appears |
|---|---|
| `fs-about-hero.jpg` | About tab, "What is frozen shoulder?" |
| `fs-about-anatomy.jpg` | About tab, "Possible causes" |
| `rueortho-logo.png` | Resources tab, clinic website card |

### Anatomy on the About tab

Optional: each appears once its file is uploaded, like the topic slots.

| Where | Image | Video |
|---|---|---|
| "Possible causes" | `fs-about-anatomy.jpg` (always shown) | `fs-about-anatomy.mp4` |
| Stage 1, Pre-freezing | `fs-stage-1.jpg` | `fs-stage-1.mp4` |
| Stage 2, Freezing | `fs-stage-2.jpg` | `fs-stage-2.mp4` |
| Stage 3, Frozen | `fs-stage-3.jpg` | `fs-stage-3.mp4` |
| Stage 4, Thawing | `fs-stage-4.jpg` | `fs-stage-4.mp4` |
