# Pauki Tower – Knowledge Stack

A complete, playable 3D stacking/tower game for **CrazyGames**, built as
FragPauki marketing (branding: FragPauki.de as text only, no external link clicks needed).

## Files
- `index.html` — the whole game (inline CSS/JS, no external fonts/images/assets)
- `three.min.js` — local Three.js copy (no Three.js CDN)
- `README.md` — this file

The only external script is the CrazyGames SDK v3
(`https://sdk.crazygames.com/crazygames-sdk-v3.js`), loaded defensively:
`try { await window.CrazyGames.SDK.init() } catch {}` and every
`gameplayStart` / `gameplayStop` call is guarded, so the game runs fully
offline/locally (e.g. via `file://`) when the SDK is absent.

## How to play
- **Click / tap / SPACE** drops the sliding knowledge book.
- Books slide alternately on the **X and Z axis** above the tower.
- The **overhang is cut off** and tumbles down — the tower gets narrower.
- A **perfect drop** (within 0.12 units) gives bonus points, builds a
  **combo** (up to x5) and the book **grows slightly** (+0.08).
- Every **5 floors** a **quiz question A/B** appears (Math / English /
  Biology, grades 5–10): correct = +50 points and the top book grows
  +0.45 on both axes; wrong = continue without a bonus (no penalty).
- **Game over** when a book misses the tower completely. Restart button,
  score / height / best score (localStorage), camera rises with the tower.
- Pauki the mascot waves from his cloud, clouds drift, stars twinkle,
  WebAudio sound effects with mute button, start screen with instructions,
  pause button / `P` / auto-pause on tab switch, responsive touch + mouse.

Book colours per subject: Math = blue, English = purple, Biology = green.

## Balancing (Arena gpt-6.3-astra blueprint, verified in code)
- Book footprint 4×4, height 0.65, slide amplitude ±5.2
- Speed: `min(7.2, 2.6 + floor × 0.105)` units/s, constant ping-pong
- Score: normal +10, perfect +10 + 5×combo, quiz correct +50
- Quiz bank: 18 A/B questions (6 per subject), shuffled, answer sides randomised

## CrazyGames notes
- SDK v3 `init()` on load, `gameplayStart` on play/resume,
  `gameplayStop` on pause/game over — all try/catch guarded.
- No external assets; cover art, Pauki, island, clouds and sounds are all
  procedural (canvas textures, Three.js primitives, WebAudio oscillators).
- Upload `index.html` + `three.min.js` together (zip) to CrazyGames.

## Test
Opened via `file://` in headless Chromium (Puppeteer, 1280×720):
Play clicked, several books dropped with timed Space presses (incl. quiz
at floor 5), screenshot shows the 3D tower, Pauki, HUD — no console errors.
