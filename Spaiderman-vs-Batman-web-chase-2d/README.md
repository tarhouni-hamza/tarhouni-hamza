# Web Chase 2D

A side-scrolling browser game about a chase across a city skyline. I built it with HTML, CSS, JavaScript, and the Canvas API, without a game framework.

It was a fun way to experiment with movement, momentum, input handling, drawing, and game state.

## Controls

| Action | Keyboard | Mouse / touch |
|---|---|---|
| Swing to the highlighted anchor | Hold `Space` | Hold click or touch |
| Pump the swing / brake | `→` / `←` | — |
| Reel the rope in faster | `↓` | — |
| Release | Let go of `Space` | Release click or touch |
| Jump / web-flip | `↑` or `W` | — |
| Dive | `↓` | — |
| Glide when no anchor is in reach | Hold `Space` | Hold click or touch |

## How the game works

- The chase gets faster as levels progress.
- The player swings using a rope/pendulum-style constraint.
- Releasing at a useful point in the swing gives extra speed.
- When no anchor is in reach, holding the input opens a limited glide.
- Audio is generated in the browser with the Web Audio API.
- The scene uses parallax layers, particles, screen shake, and a camera that looks ahead.

## Run locally

No install is needed. Open `index.html` in a browser.

Or start a local server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Files

- `index.html` — page and HUD.
- `style.css` — layout and styling.
- `game.js` — game state, input, simulation, rendering, and audio.

## License

MIT. See [LICENSE](LICENSE).
