# Pomo Nook 🌱

A cozy, ad-free, open-source Pomodoro timer with a small room that grows as you focus. Mochi, a little sprout, studies while you work and relaxes during breaks; finished sessions earn coins to spend on furniture, outfits and room themes.

**Live site:** https://thanmayroobanathans.github.io/neh/

The whole app is a single file, `index.html`: no build step, no server and no tracking. All data stays in the browser's `localStorage`.

## Getting started

Open `index.html` in a browser, or serve the folder locally:

```sh
python3 -m http.server 8000   # then visit http://localhost:8000
```

Pushes to `main` are published to GitHub Pages by `.github/workflows/jekyll-gh-pages.yml`.

## Features

- **Timer.** Pomodoro with configurable focus, short break, long break and sessions before a long break (default 25/5/15/4), plus a stopwatch mode. A "keep going" bonus when a session ends, a three-second countdown beep, and confirmations for stop, reset and phase switches. Timing is timestamp-based and driven by a Web Worker, so it stays accurate in background tabs.
- **Quests.** Add, edit and delete quests, attach one to the timer, track focus time per quest and see an "all quests completed" banner.
- **Force mode.** A full-screen lock view with no pause button that counts tab switches as distractions.
- **Room and shop.** An animated character (idle, studying, relaxing, celebrating), 9 furniture items you can place, hide and drag, 6 outfits, 5 themes and a café with one free drink a day.
- **Statistics.** Today, a 7-day chart and a monthly table of focus time, break time and sessions; streaks and a daily first-session reward.
- **Save integrity.** Checksummed saves with automatic backup and corruption recovery. Rewards pause when the clock looks wrong (time running backwards, timezone jumps, server/local mismatch).
- **Settings.** English and Hindi, volume, procedural lo-fi music, sound effects, notifications with a blocked-permission warning, keep-screen-on (Wake Lock), and export, import or delete all data.
- **Accessibility and robustness.** Reduced-motion support, a single-active-tab guard and a keyboard shortcut (Space to start or pause).

## Adding a language

Add an entry to `LANGS` and a matching key table to `I18N` in `index.html`. All interface strings are keyed (for example `MSG_STOP_CONFIRM`); missing keys fall back to English.

## Roadmap

`docs/PROMPT.md` specifies a native Android version: foreground-service notification, ML Kit face check, Firebase sign-in and cloud save, friends and gifts, 60+ locales, ads and billing. This web version implements the offline core of that specification.

## License

MIT. See [`LICENSE`](LICENSE).
