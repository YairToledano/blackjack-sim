# ♠ Vegas Strip Blackjack

A casino-accurate Blackjack simulator with an exact expected-value decision engine, built as a single self-contained web app.

[![Play Now](https://img.shields.io/badge/▶_Play_Now-Live_Demo-d4af37?style=for-the-badge&labelColor=0c3d24)](https://yairtoledano.github.io/blackjack-sim/blackjack.html)

## About

This project is a Vegas Strip-style Blackjack game built to explore probability, card-counting theory (the Hi-Lo system), and exact expected-value computation in a real, playable form. It started as a faithful implementation of standard casino rules and grew into a small research tool: every "best move" recommendation is derived by recursively computing outcome probabilities against the actual remaining shoe composition, rather than looked up from a static chart.

This is a learning and demonstration project. It is not a real-money gambling product, does not connect to any wagering service, and is not intended to generate an edge at an actual casino.

## Features

- **6-deck shoe** (1, 2, 4, 6 or 8 decks selectable) with cryptographically-seeded shuffling and realistic penetration; a "Shuffling..." animation plays when the cut card is reached
- **Standard Vegas Strip rules**: dealer stands on soft 17 (S17, or H17 in settings), double after split (DAS), late surrender, blackjack pays 3:2, split aces get one card
- **Exact composition-dependent EV engine**: computes the expected value of hitting, standing, doubling, splitting and surrendering from the cards actually left in the shoe, in a background Web Worker
- **Strategy coach**: every decision is compared with the exact-EV best play. Stats track your optimal-decision percentage and the total EV given up; optional "Coach feedback" shows a short note such as "Hit gave up 0.12 units vs Stand"
- **Up to 5 seats** with drag-and-drop chip betting, plus bot players that always make the exact-EV best play and never touch your bankroll
- **Auto Deal**: an always-visible toggle that re-places the same bets about 1.3 s after each round (trimmed to fit your bankroll, and switched off when you run out of chips)
- **Live Hi-Lo card counting**: running and true count, counting only cards that have been revealed
- **Count Training**: Easy / Medium / Hard (1, 3 or 5 seats at increasing speed), with random running-count and true-count quizzes that state the decks remaining, plus streak and accuracy tracking
- **Bet-sizing advisor**: suggests a bet spread from the current true count, using a simplified advantage-play model
- **Stats**: hands, wins and losses, realized house edge, a bankroll sparkline and a log of the last 20 hands
- **Looks**: three table themes (Classic Green, Midnight Blue, Burgundy), three card-back designs, a padded rail and printed felt, 3D chips, and win and loss chip animations. Reduced-motion settings are respected
- **Keyboard shortcuts** (desktop): Space deal, H / S / D / P / R for hit, stand, double, split, surrender, B for a hint, ? for help
- **Remembers your session**: bankroll, rules, theme, card back, sound and display settings, stats and best training streak are kept in local storage (the game still works if storage is blocked)
- **Progressive Web App**: installable to a phone home screen and fully playable offline after the first load

## How it works

Most Blackjack strategy guides are built from *basic strategy*: a fixed table of "correct" plays computed under the assumption of an infinite, unchanging deck. It's a good baseline, but it ignores the fact that a real shoe depletes as cards are dealt — the composition of what's left shifts hand by hand.

This project's decision engine does not use a lookup table. For any given hand, it recursively enumerates the possible outcomes of each legal action against the *actual* cards remaining in the shoe at that moment, weights them by their true probability, and returns an exact expected value for each option. The recommendation you see is computed live, from the real state of the game, not approximated from a static chart. The Hi-Lo count is displayed alongside it as a reference for how a human player would approximate the same information at the table — the engine itself doesn't need to approximate, since it has exact knowledge of the shoe.

<!-- SCREENSHOT: add a screenshot or short GIF of the table in play here. -->

## Tech stack

- Plain HTML, CSS, and JavaScript — no frameworks, no build step, no external dependencies
- Web Audio API for procedurally generated sound effects
- Service Worker (`sw.js`) + Web App Manifest (`manifest.json`) for offline support and installability

## Performance

Measured in headless Chrome with DevTools CPU throttling at 4x (a rough stand-in for a mid-range phone), with 3 bot seats and 2 player seats. Chrome's throttling does not slow Web Workers, so engine timings were taken by running the same engine on the throttled main thread.

| | Before | Now |
|---|---|---|
| Exact-EV recommendation, cold worst case (3,3 v 2) | 6.6 s, on the main thread | ~1.0–1.4 s, in a background worker |
| Recommendation during normal play (p95) | 2.4 s | 76–150 ms |
| EV memo after 30 hands / JS heap | 1.9M entries / 662 MB | ~14k entries / ~8 MB |
| Full table re-render (median) | 23 ms | 3–4 ms |
| Worst frame gap while dealing | 550 ms | 67–183 ms (layout/paint, not script) |

What changed: the EV engine runs in an inline Web Worker (still one HTML file, works offline), its memo is cleared every deal and capped, its keys are exact integers instead of strings, the dealer distribution is cached per shoe composition, the table reuses DOM elements instead of rebuilding them, and audio setup happens on a tap instead of mid-animation. Recommendations are bit-for-bit identical to before.

**Conclusion: stay on the web stack.** The worst cases left are the first decision on small pairs and soft hands, and they no longer freeze the table because they run off the main thread. Porting only the EV engine to WebAssembly was estimated at 3–6x faster, still likely above 100 ms at 4x. Flutter or native Swift would mean rewriting the whole app and giving up the single offline web page.

## Tuning the deal speed

Two plain constants at the very top of the main script in `blackjack.html` set the pace of the whole game:

```js
const DEAL_FLIGHT_MS = 450;    // how long one card flies from the shoe to its spot
const DEAL_INTERVAL_MS = 750;  // start-to-start time between two dealt cards
```

Everything else is derived from them: the hole-card flip is 1.5x the flight, a bot waits at least one flight (and always until its previous card has landed) before acting, and the landing sound fires when each card lands. Count Training's levels multiply the interval (1x, 0.8x, 0.6x). To deal faster, lower both numbers; keep `DEAL_INTERVAL_MS` at or above `DEAL_FLIGHT_MS` if you want each card to land before the next one starts. With reduced motion turned on the cards don't fly and the interval is fixed at 70 ms.

For automated checks, open `blackjack.html?test=1`: all deal timings become ~0, sound is muted, animations are skipped, and saved data is kept separate from normal play.

## Running locally

No build step and nothing to install. Either:

- Open `blackjack.html` directly in a browser, or
- Serve the project folder with any static file server, for example:

  ```bash
  npx serve .
  # or
  python -m http.server
  ```

Serving over `http://` (rather than opening the file directly) is required for the service worker to register, which is what enables offline play.

## Installing on mobile

1. Open the GitHub Pages link for this project on your phone.
2. In your browser's menu, choose **Add to Home Screen** (iOS Safari) or accept the **Install app** prompt (Android Chrome).
3. Launch it from the home screen icon — it will continue to work with no internet connection.

## Disclaimer

This project is for educational and entertainment purposes only. It does not involve real money, does not facilitate real gambling in any form, and is not affiliated with any casino. The bet-sizing and advantage-play suggestions are simplified illustrative models, not financial advice, and are not a guarantee of any outcome.

## License

Released under the [MIT License](LICENSE).
