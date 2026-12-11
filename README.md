# Yoga Panic

A silly 3D yoga game that runs in the browser. The instructor walks into his house, chats with you, then teaches a class where you hit the right key for each pose before the timer runs out.

## Play

**Play in your browser: https://mugdot.github.io/yoga-panic/**

To run it locally instead, you need Python (for a tiny local web server) and an internet connection (three.js loads from a CDN).

```powershell
python -m http.server 8765 --directory yoga
```

Then open http://localhost:8765/game.html and click **Enter the studio**.

## Controls

| Key | Pose |
|---|---|
| A | Mountain |
| S | Tree |
| D | Warrior II |
| F | Downward Dog |
| J | Chair |
| K | Star |
| Space | Mash to get back up after a fall · skip a line in the intro |
| M | Music on / off |
| Esc | Skip the intro |

Drag to orbit the camera, scroll to zoom.

## What's in here

| Path | What it is |
|---|---|
| `yoga/game.html` | The game: house, intro, poses, scoring, get-up mechanic, voice lines, generated lo-fi music |
| `yoga/rigged.glb` | The character model, auto-rigged with UniRig |
| `yoga/voice/` | Voice lines cut from one recording |
| `yoga/index.html` | Earlier fully-coded procedural instructor (no model file needed) |
| `yoga/script.md` | Comedy sketch script built around the game |
