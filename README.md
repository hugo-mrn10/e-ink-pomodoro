# E-Ink Focus Timer

An ultra-lightweight Pomodoro timer (50 min Focus / 10 min Break) for e-ink e-reader browsers, with built-in focus tips and quotes.

- **Black & white only:** high contrast, no grays or gradients.
- **Lightweight:** single `index.html` file, no frameworks, no icons, system fonts, ES5 JavaScript.
- **Minimal repaints:** no CSS animations, cached DOM elements, updates only when content changes (title updates only on session switch).

Open [https://hugo-mrn10.github.io/e-ink-pomodoro/](https://hugo-mrn10.github.io/e-ink-pomodoro/) in your e-reader's browser and bookmark it.

## Usage

- **Play / Pause:** start or pause the session.
- **Skip:** jump to the next session (`50:00 Focus` or `10:00 Break`).
- Remaining time uses the system clock (`Date.getTime()`), so it catches up after sleep.
- Disable auto-sleep in your e-reader settings if you want the timer to stay visible.
