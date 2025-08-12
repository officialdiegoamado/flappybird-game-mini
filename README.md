# Flappy Mini (HTML5 Canvas)

A tiny Flappy Bird–style game you can play in the browser. Click / tap / press **SPACE** to flap. Press **R** to restart.

![Screenshot](assets/screenshot.png)

## Live Demo (GitHub Pages)
Once you push this repo, enable **GitHub Pages** and set the source to your `main` branch. Because this project has an `index.html` at the root, the game will be served automatically at:

```
https://<your-username>.github.io/<repo-name>/
```

### Quick Start
```bash
# clone your repo
# copy these files into it, then commit & push
open index.html  # or double-click to play locally
```

### Controls
- **SPACE / Click / Tap** – Flap
- **R** – Restart

### How it works
- Single HTML page with a `<canvas>` and a ~150-line JavaScript loop
- Simple physics (gravity/jump), rectangle pipes, circle-collision bird
- Recycled pipes for infinite scrolling and scoring

### Tweak difficulty
Inside `index.html`, change these constants:
```js
const GRAVITY = 0.5;
const JUMP = -9.8;
const GAP = 190;
const PIPE_W = 70;
const SPEED = 3.2;
```

### Assets
This repo includes placeholders:
```
assets/
  sprites/   # put PNG sprites here (bird, pipes, background)
  sounds/    # put WAV/MP3 here (flap, score, hit)
```
The current build draws simple shapes so it has **no external dependencies**.

### License
MIT — see `LICENSE`.

---
If you like this, ⭐ the repo and tag me! 😄
