# Air Drawing

A browser app that lets you draw in mid-air in front of your webcam using just your index finger, with an optional game mode where an AI tries to guess what you drew.

## Why this idea

I wanted to try MediaPipe's hand-tracking model for something more tactile than a demo — turning a fingertip into a drawing tool felt like the simplest idea that would actually show off whether the tracking was precise and stable enough to use (hand landmark jitter is the real test of a hand-tracking pipeline, not just "can it detect a hand"). Once drawing-in-the-air worked, sending the result to a vision-capable LLM to guess the drawing was a natural next step — it turns a tech demo into an actual game (a solo version of Pictionary against an AI) and gives the tracking accuracy a fun, visible stake.

The project also has a `ROADMAP.md` written as a handoff document for a future AI assistant (addressed to "future Opus") picking up the work, describing the module structure, module responsibilities, and rules for how to extend it — this was built iteratively with Claude Code as a development partner.

## How it works

**Stack**: Vite + TypeScript, no UI framework. MediaPipe Tasks Vision `HandLandmarker` for hand tracking, Canvas 2D for rendering, and the OpenAI API (`gpt-4o-mini`) for drawing recognition.

**Pipeline** (`src/`):
- `camera.ts` — opens the webcam via `getUserMedia` and tries to minimize camera zoom where the device supports it.
- `tracker.ts` — wraps `HandLandmarker`, only re-running detection when the video frame actually changes.
- `gestures.ts` — classifies which fingers are extended into a gesture, debounced over several frames to avoid flicker: ☝️ index finger only = draw, ✊ fist = pen up, 🖐️ open palm = erase.
- `smoothing.ts` — applies a One Euro Filter to the tracked fingertip coordinate to remove the jitter raw landmark data has, so strokes come out smooth instead of shaky.
- `drawing.ts` — a small pen state machine driving stroke rendering, a `destination-out` composite-mode eraser, and PNG export.
- `main.ts` — the `requestAnimationFrame` loop that ties everything together, plus UI bindings and the mirrored coordinate transform (so the drawing matches what you see of your own hand, not a flipped version).
- `strokes.ts` — stroke history with undo support.
- `game.ts` — the "AI guesses what you drew" game mode: a timed round picks a random word, you draw it, the canvas is captured and sent for judging, and the game fuzzy-matches the AI's guess against the target word.
- `ai.ts` — the OpenAI client. The canvas is composited onto a white background and sent as a PNG to `gpt-4o-mini`, which returns its best guess at what was drawn.

**API key handling**: by default, the app runs the OpenAI call directly from the browser using a key you paste in once (stored in `localStorage`). For anything public-facing, `server/cloudflare-worker.js` is a small Cloudflare Worker proxy that holds the API key as a server-side secret instead, so the app can be deployed (e.g. to GitHub Pages) without exposing a key to visitors — point the build at it with the `VITE_API_PROXY` env var and the key-entry UI is skipped entirely.

**Testing**: Vitest covers the gesture classifier, the smoothing filter, stroke history, and the game's word-matching logic (`test/`).

## Running it

```sh
npm install
npm run dev     # starts on port 5173 (or the next free port)
npm run build   # type-checks with tsc, then bundles with vite — must pass before committing
npm test        # runs the vitest suite
```

AI recognition requires an OpenAI API key, which the app prompts for on first use and stores in `localStorage` under `openai-api-key` (or set `VITE_API_PROXY` at build time to route through the Cloudflare Worker proxy instead — see `server/README.md`).
