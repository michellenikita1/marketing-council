# The Marketing Council (GitHub version)

A free "council conductor". You type one idea, it interviews you, picks the right
famous marketers for the job, and writes the prompts you paste into Claude so they can
debate. It ends with your hand-off prompt for a day-by-day plan.

There's no AI inside this page, so it costs nothing to run and has no keys to steal.

## Passkey
- Default passkey: `makeitmove` (capitals don't matter).
- To change it, open `make-passkey.html`, make a new code and paste it into `index.html`
  after `PASS_HASH=`.
- It's a polite lock that keeps casual visitors out. It isn't real security, because
  anyone who reads the page code could get past it, so keep nothing private in this repo.

## Saved sessions
Saved in the browser you use, on that device only. Use "Download session" to keep a copy.

## Install it as an app
- **PC (Chrome or Edge):** open the site and click **Install app** at the top, or the install icon in the address bar.
- **Android (Chrome):** menu (⋮) → **Add to Home screen** / **Install app**.
- **iPhone (Safari):** Share → **Add to Home Screen**.
The round-table icon comes from the `icons` folder.

## What's in here
- `index.html`: the app
- `manifest.webmanifest`, `sw.js`, `icons/`: what makes it installable
- `make-passkey.html`: makes a new passkey code
