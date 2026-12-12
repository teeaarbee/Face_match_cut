# Face Time-Lapse (Face_match_cut)

A browser tool that turns a set of face photos into an aligned time-lapse, the "one photo a day" style video. Upload the photos, it finds the face in each one, lines the eyes up to the same spot and size, and plays them back as an animation you can export as a GIF or a video. Everything runs locally in the browser.

## Features

- **Upload**: drag and drop or pick JPG, PNG or HEIC/HEIF files (HEIC is converted in the browser with heic2any). Around 50 photos is the recommended maximum.
- **Face detection**: face-api.js (Tiny Face Detector plus the 68 point landmark model) finds the eyes in every photo.
- **Alignment**: each frame is rotated, scaled and moved so the midpoint between the eyes sits at 50% width and 40% height of the canvas. "No Alignment" shows the photos centred and unaligned instead.
- **Zoom**: a slider for how large the face is in the frame, plus an **Auto-fit** button that picks the largest zoom where no photo's edges come into view.
- **Playback speed**: adjustable frames per second (10 by default).
- **Export**: GIF (gif.js) or video recorded from the canvas with MediaRecorder. The video is MP4 where the browser supports recording it, otherwise WebM.

## Usage

Open `index.html` in a modern browser (Chrome works best for video export). No build step. It needs an internet connection, because face-api.js, gif.js, heic2any and the face detection models are loaded from public CDNs.

If your browser blocks loading the models from a `file://` page, serve the folder instead:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Files

```
index.html   layout and controls
script.js    loading, face detection, alignment, playback and export
style.css    styling
Cena/        sample photos used for testing
```

Status: works, last changed December 2025.
