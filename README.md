# 문댕과 친구들 (Moondaeng and Friends)

A timed match-3 puzzle game where you match cat tiles. It is a single `index.html` file, with no build step and no dependencies to install. The game's interface is in Korean.

Live version: https://sogwon.github.io/cat/

## How to Play

- Six kinds of cats are placed on an 8×8 board.
- Swap two adjacent tiles to line up three or more of the same cat in a row or column, and they disappear.
- Swap by pressing a tile and dragging it, or by tapping two tiles one after the other.
- You start with 60 seconds, and every match adds time (up to 90 seconds). The game ends when time runs out.

## Rules

| Item | Details |
|---|---|
| Score | Tiles cleared × 10 × combo level |
| Combo | Each chain reaction from a single move raises the combo level, increasing both the score and the bonus time |
| Striped tiles | Created by matching four or more at once. When cleared, they wipe out an entire row or column |
| Hint | If you make no move for 5 seconds, tiles that can be matched wiggle |
| Shuffle | When no moves are left, the board is shuffled automatically |
| Stars | One star each at 1,000, 3,000, and 6,000 points |

The best score and the sound setting are stored in the browser's `localStorage`.

## Running

Open `index.html` in a browser. To serve it from a local server instead:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

The fonts (Jua, Gowun Dodum) are loaded from Google Fonts, so the page falls back to default fonts when offline.

## Development and Deployment

This repository is the working copy for the next stage of development. The live version is `cat/index.html` in the [sogwon.github.io](https://github.com/sogwon/sogwon.github.io) repository; to deploy, copy this repository's `index.html` to that location and commit it.
