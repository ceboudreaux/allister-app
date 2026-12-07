# Letter Match

A shuffled letter keyboard game for Allister. Live at [allister.app](https://allister.app).

The game shuffles the alphabet and asks for letters one at a time. It has a red theme, with robot, dinosaur, and rocket celebrations. No reading is needed. Press Space or Enter to play again.

## Settings

A small gear button in the top-right corner opens an icon-only settings menu (no text) with two toggles:

- **On-screen keyboard** (keyboard icon): shows a staggered QWERTY keyboard along the bottom of the screen. The current target letter's key glows gold and moves with each new letter. The key Allister actually presses flashes too: bright white for a correct key, a coral outline for a wrong one. The on-screen keys are display-only; answers come from the physical keyboard. Default: off.
- **Celebrations** (party-popper icon): turns the success sound and the celebration animations (card pop, robot/dinosaur/rocket buddies, sparkles, finale fanfare) on or off together. When off, a correct answer still moves on to the next letter, just quietly. The gentle "try again" sound for a wrong key is unchanged. Default: on.

An "on" toggle is lit cream with a gold glow; an "off" toggle is dimmed and crossed out. Both settings are saved in `localStorage` (`allisterLetterSettings`) and persist across reloads. The settings controls are mouse/touch only (not focusable), so typing or pressing Space/Enter never opens or changes them.

## Run locally

Open `public/index.html` in a browser.

## Deploy

```bash
npx wrangler deploy
```

This deploys the Cloudflare Worker `allister-letter-game` to [https://allister.app](https://allister.app) and [https://www.allister.app](https://www.allister.app).
