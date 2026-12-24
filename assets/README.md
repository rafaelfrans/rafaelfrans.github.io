# Adding photos and clips

Put image and video files in this `assets/` folder. Keep names short and lowercase, matching the comments in `index.html`.

Current files and slots:

- `push-v1-rollout.gif`, `push-v3-rollout.gif`, `push-v1-training.gif` (already on the PiPER project)
- `piper-flange-1.jpg` and `piper-flange-2.jpg` (already converted from HEIF; keep using JPG for new photos)
- `piper-rig.jpg`
- `aerial-scaling-plot.png`
- `frc-swerve.jpg`
- `soccer-tracking.jpg`
- `rise-session.jpg`

After a file is in place, open `index.html`, uncomment the matching `<img>` (or `<video>`) tag, and delete the placeholder `<div>`. Commit and push to `main`. GitHub Pages will update the live site.

On a Mac, convert HEIF with: `sips -s format jpeg photo.HEIC --out assets/photo.jpg`
