# Pocket IQ

An endless quarterback read game. Read the defense, pick your receiver, deliver the
ball - and get graded on the decision, not just the result.

Single self-contained HTML file. No build step, no dependencies.

## Play

Open `index.html` in any browser, or serve the folder with any static server.

## Controls

- `SPACE` - snap the ball / next play
- `WASD` - move the quarterback (stays behind the line of scrimmage)
- `M` - send a receiver in motion (man defenders follow, zone defenders don't)
- Click a receiver - touch pass; hold - bullet; right click - lob
- `1-4` / `Shift+1-4` - keyboard fallback for bullet / touch
- Click the sideline - throw the ball away
- `R` on the result card - redo the same down

## Features

- 11 coverages including Cover 6, Tampa 2 and four blitzes, with a chance of a
  disguised shell
- Route concepts matched against coverage on 3rd/4th down
- Real after-the-catch simulation with blocking, pursuit and touchdowns
- Drive with down & distance, stakes-aware grading and an NFL-style passer rating
- Post-play review: best read analysis with a rewindable replay of the decision moment

## Deploy on GitHub Pages

1. Push this repo to GitHub.
2. Settings -> Pages -> Deploy from a branch -> `main` -> `/ (root)`.
3. The game is served at `https://<user>.github.io/<repo>/` (index.html is the entry point).
