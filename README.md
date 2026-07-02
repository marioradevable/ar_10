# The Loop, Standing Still — AR Exhibition

Point a phone at a hanging drawing; the drawing's animated loop plays on top,
tracked to the paper. Runs in the phone browser (Safari on iPhone, Chrome on
Android). No app, no accounts, no fees, unlimited viewers, unlimited time.

---


## Orientation — IMPORTANT

This exhibition uses **vertical / portrait A4** backgrounds (210×297mm, ratio 1.414).
Tell students to make BOTH the drawing and the exported video in this portrait shape.
Portrait matches how people hold phones, fills more of the camera frame, and tracks
more stably. Ask viewers to hold the phone upright — landscape/rotated tracking is
less reliable.


## One-time setup (do this once, before the course)

1. Create a free account at github.com.
2. Make a new repository (Public). Any name, e.g. `ar-exhibition`.
3. Upload the CONTENTS of this folder (so `ar.html`, `index.html`, `students.json`,
   and the folders `lib/`, `targets/`, `videos/`, `tools/` sit at the top level —
   NOT the folder itself).
4. Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.
5. Wait ~1 minute. Your site is at `https://YOURNAME.github.io/YOURREPO/`.

### Test it works
On your phone in Safari/Chrome, open:
`https://YOURNAME.github.io/YOURREPO/ar.html?id=card`
Tap Begin, allow the camera, point at the test card image
(`targets/vcard-source.png` — open it on a screen or print it).
You should see the camera feed, then a green ball animating on the card.

---

## Adding students (the evening of day 4)

You need TWO files per student:
- their **scanned background** (jpg or png)
- their **exported animation** (mp4, with the background baked in)

Then:

1. Open **`tools/add-students.html`** in Chrome on your computer
   (double-click won't work for the camera parts, but for this tool it's fine to
   open it from the published site: `https://YOURNAME.github.io/YOURREPO/tools/add-students.html`).
2. Wait for "AR engine ready".
3. For each student: type their **name**, choose their **scan**, choose their
   **video**. The row turns green "✓ Ready" when all three are in.
   (Backgrounds are pre-set to A4 portrait (vertical). Leave the ratio at 1.414.)
4. Click **Build package**. It downloads **`ar-students-package.zip`**.
5. Unzip it. Inside are `students.json`, a `targets/` folder, and a `videos/` folder.
6. Upload those into your GitHub repo:
   - `students.json` → replace the one at the top level
   - the `.mind` files → into the `targets/` folder
   - the `.mp4` files → into the `videos/` folder
   (In GitHub: Add file → Upload files → drag them in. It keeps the folders.)
7. Commit. Wait ~1 minute.

That's it. Every student now has a link:
`https://YOURNAME.github.io/YOURREPO/ar.html?id=STUDENTID`
and they're all listed on the home page `https://YOURNAME.github.io/YOURREPO/`.
The student IDs are their names in lowercase with dashes (e.g. "Maria S." → `maria-s`).
The exact links are printed in the tool and in `students.json`.

### Adding more later / fixing one
Re-run the tool with just the students you're adding or fixing, upload the new
files the same way. `students.json` in the tool's output only contains the
students you loaded that session — so if you're ADDING to existing ones, either
load everyone again, or merge by hand (it's plain text: {"id": {...}, ...}).
Easiest: load ALL students each time so the students.json is always complete.

---

## Exhibition setup

- Print one QR code linking to `https://YOURNAME.github.io/YOURREPO/` and put it
  at the entrance — visitors tap a name, then point at that drawing.
- Or a small QR next to each frame linking straight to that student's
  `ar.html?id=...` — smoothest for visitors.
- Any free QR generator works.

For best tracking: hang drawings flat, light them evenly, avoid glare. Tell
viewers to fill the screen with the drawing and hold steady for a second.

---

## Exporting the animation (for students, in TVPaint)

- File → Export → MP4 (H.264).
- Include the background layer (baked in) — the loop plays over the drawn bg.
- Keep the loop seamless (last frame flows into first).
- 1080px on the long edge is plenty; keep files a few MB so they load fast.
- Mute/no audio (muted video autoplays reliably).
- If a video won't play on iPhone, it's probably H.265 — re-export as H.264.

---

## Troubleshooting

- **"No drawing is registered for X"** → that id isn't in students.json, or the
  files didn't upload. Check the id spelling (lowercase-with-dashes).
- **Black screen** → make sure `lib/`, `targets/`, `videos/` and `students.json`
  are all at the top level of the repo. Fully reload (close tab, reopen).
- **Camera only fills part of the screen** → hard-reload; this build fills the
  screen. On iPhone use Safari, not an in-app browser.
- **Won't recognise the drawing** → fill the frame with it, more light, less
  glare, hold steady. Physical drawings track better than images on a screen.
- **Old version keeps showing** → browser cache. Close the tab and reopen, or
  use a Private tab.

## Files
- `ar.html` — the viewer (reads `?id=`)
- `index.html` — home page, auto-lists everyone from students.json
- `students.json` — the student list (generated by the tool)
- `tools/add-students.html` — the tool that compiles targets + builds the package
- `tools/compile-target.html` — manual single-target compiler (backup)
- `card-test.html` — self-contained one-file test (no other files needed)
- `lib/` — the AR engine (A-Frame, MindAR, JSZip) — all local, no internet needed
- `targets/`, `videos/` — the drawings' tracking files and loops
