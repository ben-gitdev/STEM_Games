# STEM Games

## Math Whiz 🎤

A simple game for kids to practice addition and subtraction by saying the answers out loud.

**Play it:** https://ben-gitdev.github.io/STEM_Games/

- Choose addition, subtraction or both, a difficulty level, the time per question and the number of questions per round.
- A countdown ring shows the time left. Say the answer into the microphone.
- A wrong answer or running out of time shows the correct answer and a Next button.
- After each round you get statistics: correct/wrong counts and fastest/slowest answer times.
- Ollie the owl cheers along. Right answers earn points (faster = more), fill the rocket's fuel tank and set off confetti; streaks of 3, 5 and 10 get a big celebration.
- At the end of a round the rocket launches – the more right answers, the higher it flies (clouds, space, the Moon or Saturn) – and the round earns 1–3 stars.
- Collect 14 stickers and keep a daily practice streak. Progress is saved in the browser on this device.

### How it listens

There are two listeners, chosen in the settings:

- **Number listener (default):** [Vosk](https://alphacephei.com/vosk) running inside the page via
  [vosk-browser](https://github.com/ccoreilly/vosk-browser) (WebAssembly). It only listens for number words,
  which makes it much more reliable for this game. It downloads a ~40 MB model the first time
  (`models/`), then works offline, and no audio leaves the device.
- **Browser speech:** the browser's built-in Web Speech API (Google in Chrome, Apple in Safari, Microsoft in Edge).
  Needs internet.

Allow microphone access when asked. If neither listener is available, answers can be typed.

### Third-party files

- `vendor/vosk.js`: vosk-browser 0.0.8 (Apache-2.0), with a small change so the page can show model download progress.
- `models/vosk-model-small-en-us-0.15.tar.gz`: Vosk small US-English model (Apache-2.0, Alpha Cephei Inc).
