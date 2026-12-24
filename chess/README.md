# JS Chess

A small two-player chess game that runs in the browser. I built it with plain HTML, CSS, and JavaScript, without a framework or build step.

It was a way for me to practise keeping track of game state and turning user clicks into changes on a board.

## Features

- 8×8 board with Unicode chess pieces.
- Click a piece, then click a destination square.
- White/Black turn indicator.
- Basic movement for each piece.
- Pawns promote to a queen.
- Restart button.

## Run it

No dependencies are needed. Open `ches_index.html` in a modern browser.

Or run a local server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Current limitations

This is a simplified chess implementation, not a complete tournament-rules engine.

- Sliding pieces do not yet correctly check every blocked path.
- Check, checkmate, and stalemate are not implemented.
- Castling and en passant are not implemented.
- Pawns promote to queens only.
- There is no move history, undo, or computer opponent.

## Things I would like to improve

- Validate every legal move, including blocked paths.
- Highlight possible moves.
- Add check and checkmate detection.
- Add castling, en passant, and move history.

## Built with

HTML, CSS, and vanilla JavaScript.
