# fog-cutter

Camera page that reduces haze and fog in live video, photos and clips.

**[Try the live demo](https://atharvkhanna.github.io/fog-cutter/)**

**Never use it to drive. Hazards hidden by fog stay hidden.**

## Features

- Side-by-side view with a divider you can drag (original on the left, cleared on the right)
- Presets for Haze, Fog and Thick fog
- Strength slider, and a Steady slider that averages still areas to reduce noise
- Open a photo or video, or use the live camera
- Measure visibility gain, which compares the original with the cleared picture
- Pictures are processed on your device and are not uploaded

## Run it

Open `index.html` in a browser with WebGL 2. It starts with a drawn sample scene.

The live camera needs a secure page, so use `https://` or a local server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.
