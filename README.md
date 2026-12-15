# 문댕과 친구들 (Moondaeng and Friends)

A timed match-3 puzzle game where you match cat tiles. It is a single `index.html` file, with no build step and no dependencies to install. The game's interface is in Korean.

Live version: https://sogwon.github.io/cat/

## How to Play

- Log in first, or tap "게스트로 시작" to play as a guest. The game cannot be started without one of the two.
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

The best score and the sound setting are stored in the browser's `localStorage`. The best score belongs to the browser, not to the logged-in account.

## Login

Players log in with Hive Axyl, either with a Username and Password (accounts are made in the "새 계정 만들기" form) or as a guest.

The game has no server, so the browser calls the Hive Axyl auth API directly, using PKCE. The `AUTH` constant in `index.html` holds the API address, the App ID and the Client ID. The App ID and the Client ID are issued in the Hive Axyl Console and are not secrets; the Client Secret is never used here and must not be added to the page.

`localStorage` also holds what login needs:

| Key | Contents |
|---|---|
| `m3auth` | The current session: access token, refresh token, expiry and player ID. Removed on logout |
| `m3dev` | The device key, one UUID per browser. Kept on logout |
| `m3guest` | The guest player ID and guest token. Kept on logout, so the same guest account is used again |

A guest account exists only through `m3guest`: once the browser's storage is cleared, that guest account cannot be reached again.

An expired session is renewed with the refresh token when the page loads or when "시작하기" is pressed. If the refresh token is rejected, the player is asked to log in again.

## Running

Open `index.html` in a browser. To serve it from a local server instead:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

The fonts (Jua, Gowun Dodum) are loaded from Google Fonts, so the page falls back to default fonts when offline. Logging in needs a network connection.

## Development and Deployment

This repository is the working copy for the next stage of development. The live version is `cat/index.html` in the [sogwon.github.io](https://github.com/sogwon/sogwon.github.io) repository; to deploy, copy this repository's `index.html` to that location and commit it.
