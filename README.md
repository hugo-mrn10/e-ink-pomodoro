# E-Ink Focus Timer

An ultra-lightweight Pomodoro timer (50 min Focus / 10 min Break) for e-ink e-reader browsers, with built-in focus tips and quotes.

- **Black & white only:** high contrast, no grays or gradients.
- **Lightweight:** single `index.html` file, no frameworks, no icons, system fonts, ES5 JavaScript.
- **Minimal repaints:** no CSS animations, cached DOM elements, updates only when content changes (title updates only on session switch).

## Online

Open [https://hugo-mrn10.github.io/e-ink-pomodoro/](https://hugo-mrn10.github.io/e-ink-pomodoro/) in your e-reader's browser and bookmark it.

## Offline (by device)

Download `index.html` from this repository first.

### Kobo (NickelMenu)

1. Install [NickelMenu](https://pgaskin.net/NickelMenu/) using [KoboPatch Web UI](https://kp.nicoverbruggen.be/) (guided USB or ZIP install), or manually (`KoboRoot.tgz` in `.kobo/`, then reboot).
2. Copy `index.html` to `.adds/timer/index.html` via USB.
3. Add this line to `.adds/nm/config` or `.adds/nm/webui-preset`:

```text
menu_item :main :Focus Timer :nickel_browser :modal:file:///mnt/onboard/.adds/timer/index.html
```

4. Safely eject your Kobo. **Focus Timer** appears in NickelMenu.

> Keep `modal:`. On firmware `4.23.15505+`, omitting it hides the exit button unless you also add `menu_item :browser :Quit :nickel_misc :home`.

### Kindle

Copy `index.html` to the root of your Kindle via USB, then open `file:///mnt/us/index.html` in the browser (three slashes). Local `file://` pages cannot be bookmarked on Kindle, and storage is session-only.

### PocketBook

Copy `index.html` to internal storage and open it in the **Browser** app. Do not use the e-book reader app, as it does not run the script.

### Android E-Readers (Onyx Boox, etc.)

Copy `index.html` to internal storage (e.g., `Documents/index.html`) and open it with a browser via `file://` (grant storage permission if prompted). For a home-screen shortcut, use Firefox, Opera, Brave, or a file manager (e.g., Total Commander), since Chrome disables shortcuts on `file://` URLs.

### Other E-Readers (Tolino, Vivlio, Nook, etc.)

Copy `index.html` to internal storage and open it in the built-in browser. Local `file://` and JavaScript support vary by model.

## Usage

- **Play / Pause:** start or pause the session.
- **Skip:** jump to the next session (`50:00 Focus` or `10:00 Break`).
- Remaining time uses the system clock (`Date.getTime()`), so it catches up after sleep.
- Disable auto-sleep in your e-reader settings if you want the timer to stay visible.
