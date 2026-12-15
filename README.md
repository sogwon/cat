# 문댕과 친구들 (Moondaeng and Friends)

A timed match-3 puzzle game where you match cat tiles. It is a static page (`index.html` and `js/payment.js`), with no build step and no dependencies to install. The game's interface is in Korean.

Live version: https://sogwon.github.io/cat/

## How to Play

- Log in first, or tap "게스트로 시작" to play as a guest. The game cannot be started without one of the two.
- Six kinds of cats are placed on an 8×8 board.
- Swap two adjacent tiles to line up three or more of the same cat in a row or column, and they disappear.
- Swap by pressing a tile and dragging it, or by tapping two tiles one after the other.
- You start with 60 seconds, and every match adds time (up to 90 seconds). The game ends when time runs out.
- When time runs out, "이어서 하기" (1,000 won) adds 30 seconds and keeps the score and the board. It can be used once per game.

## Rules

| Item | Details |
|---|---|
| Score | Tiles cleared × 10 × combo level |
| Combo | Each chain reaction from a single move raises the combo level, increasing both the score and the bonus time |
| Striped tiles | Created by matching four or more at once. When cleared, they wipe out an entire row or column |
| Hint | If you make no move for 5 seconds, tiles that can be matched wiggle |
| Shuffle | When no moves are left, the board is shuffled automatically |
| Stars | One star each at 1,000, 3,000, and 6,000 points |

The best score and the sound setting are stored in the browser's `localStorage`. The best score is kept per account, but only in that browser: it is not saved on a server, so it does not follow the account to another browser or device.

## Login

Players log in with Hive Axyl, either with a Username and Password (accounts are made in the "새 계정 만들기" form) or as a guest. Login uses the Hive Axyl JavaScript SDK 1.0.1, loaded from jsDelivr with a pinned version and an `integrity` hash. To update the SDK, change the version and the hash together (the hash for each version is on the Hive Axyl JavaScript release page).

A guest can turn the guest account into a Username account with "계정으로 전환" on the title screen. The player ID stays the same, so the best score is kept. From then on the guest token no longer works and the player logs in with the Username.

The `AUTH` constant in `index.html` holds the App ID and the Client ID. They are issued in the Hive Axyl Console and are not secrets; the Client Secret is never used here and must not be added to the page.

The SDK keeps tokens in memory only, so reloading the page signs the player out. The guest credential is kept in `sessionStorage` (`m3guest`) as the SDK requires: it lasts until the tab is closed, and after that the guest account cannot be reached again unless it was turned into a Username account first. For this reason a guest must turn the account into a Username account before paying.

`localStorage` holds:

| Key | Contents |
|---|---|
| `m3best:<player ID>` | The best score of that account |
| `m3cont:<player ID>` | "이어서 하기" uses the account holds after paying |
| `m3paid:<player ID>` | Payment transactions already granted, so a payment is never granted twice |

A best score saved before login existed (the old `m3best` key) is moved to the first account that logs in on that browser. Keys left by the previous login version (`m3auth`, `m3dev`, `m3guest`) are removed when the page loads.

## Payment

"이어서 하기" is sold through Hive Axyl PG payment. The `PAY` constant in `index.html` holds the product ID (`continue_30s`), the seconds it adds, the country, language and currency, and the namespace for `accountUuid`. Never change the namespace.

`js/payment.js` is the payment recipe from [hiveaxyl-sdk-example-js](https://github.com/com2usplatform/hiveaxyl-sdk-example-js) (`recipes/payment.ts`, commit ea66b0a), compiled to JavaScript. It is licensed under the Apache License 2.0; see `js/LICENSE.txt` and `js/NOTICE.txt`.

The flow:

1. The button opens the payment window, and the player pays there.
2. When the window closes, or when the player comes back to the game tab, the page looks for the paid purchase.
3. The page verifies the receipt with `POST /payment/v1/purchase/verify`, using the paying player's access token.
4. If the receipt is valid and not cancelled, the account gets one use, the game resumes, and the purchase is closed.

Hive Axyl recommends verifying receipts on a game server. This game has no server, so the browser verifies them. "이어서 하기" only has an effect inside the player's own browser, so a server would not stop a player from changing it; the PG still charges the real price.

If a payment is not found right away, "결제 다시 확인" looks again. The page also looks again after each login and when the player comes back to the tab.

Payment needs these in the Hive Axyl Console (project `pumila.game1`, App ID `pumila.game1.web.direct.1`):

- PG company credentials and payment methods (`결제 > PG 설정`)
- A price tier in use (`결제 > 가격 등급`)
- The product `continue_30s` (`결제 > 상품 등록`)

Until the product is registered, the button only appears when the account already holds a use. To test with the sandbox payment server, set `PAY.sandbox` to `true`, and set it back to `false` before deploying.

## Running

Serve the folder from a local server. Opening `index.html` directly from disk does not work, because browsers do not load the payment module (`js/payment.js`) from a `file://` page.

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

The fonts (Jua, Gowun Dodum) are loaded from Google Fonts, so the page falls back to default fonts when offline. Logging in and payment need a network connection.

## Development and Deployment

This repository is the working copy for the next stage of development. The live version is `cat/index.html` in the [sogwon.github.io](https://github.com/sogwon/sogwon.github.io) repository; to deploy, copy this repository's `index.html`, `js/` and `icons/` folders into `cat/` there and commit them.

`icons/` holds the app icon (`icon.svg`, `icon-1024.png`, `icon-512.png`) and the favicon (`favicon.svg`, `favicon.ico`, `favicon-32.png`, `favicon-64.png`, `apple-touch-icon.png`). The PNG and ICO files are rendered from the two SVG files; edit the SVG and render them again to change them.
