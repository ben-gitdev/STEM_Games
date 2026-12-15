# STEM Games – notes for Claude

## Git workflow

- After a change is tested, commit it and **push straight to `main`** (as well as the working branch).
  No need to ask first. The site is served from `main` by GitHub Pages:
  https://ben-gitdev.github.io/STEM_Games/
- Don't open pull requests unless asked.

## Project

- **Math Whiz** (`index.html`): a kids' addition/subtraction game answered by voice. One self-contained
  HTML file (CSS and JS inline), no build step. Plain JS, `'use strict'`, no frameworks.
- Two speech engines, chosen in settings:
  - **Number listener** (default): Vosk in WebAssembly. `vendor/vosk.js` is vosk-browser 0.0.8 with a small
    local patch (the worker posts `progress` events). `models/vosk-model-small-en-us-0.15.tar.gz` is the
    official Vosk model, cached by the browser in IndexedDB (`/vosk`). Recognition is limited to number words
    for the chosen level (`grammarFor`).
  - **Browser speech**: the Web Speech API, with iOS workarounds (tap to start, no Web Audio).
  - Typing always works as a fallback.
- Progress (stars, stickers, high scores, daily streak) is kept in `localStorage` (`mathwhiz.progress`);
  settings in `mathwhiz.settings`.
- `.nojekyll` makes GitHub Pages serve files as they are.

## Testing

- Serve the folder over HTTP (`python3 -m http.server`): the number listener doesn't run from `file://`.
- Playwright with Chromium works for end-to-end checks:
  - Browser speech: stub `window.SpeechRecognition` in an init script and fire fake results.
  - Number listener: launch Chromium with `--use-fake-ui-for-media-stream --use-fake-device-for-media-stream
    --use-file-for-fake-audio-capture=<16 kHz mono wav>`; spoken numbers can be made with `espeak-ng`.
- Check phone-sized layouts (e.g. Playwright's `iPhone 13` device) – most players are on phones.
