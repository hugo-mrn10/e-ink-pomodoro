# E-Ink Focus Timer

An ultra-lightweight Pomodoro timer (50 min Focus / 10 min Break) built for e-ink e-reader browsers (Kobo, Kindle, PocketBook, Android e-readers, etc.), with built-in focus tips and quotes.

**Live site:** [https://hugo-mrn10.github.io/e-ink-pomodoro/](https://hugo-mrn10.github.io/e-ink-pomodoro/)

## Why this version?

- **100% Black & White:** Maximum contrast with no grays or gradients to minimize ghosting.
- **Fast & Lightweight:** Single `index.html` file, zero frameworks, no icons, system fonts only, and ES5 JavaScript for older WebKit browsers.
- **Minimal Repaints:** No CSS animations, cached DOM elements, `textContent` updates only when text changes, and page title updated only when switching sessions (`Focus` / `Break`).
- **Responsive:** Centered, compact layout designed to fit e-reader screens.

---

## Installation

### 1. Online (Recommended — works on most e-readers)

Enable **GitHub Pages** on your repository (**Settings → Pages**), then open this URL in your e-reader's web browser and bookmark it:

```text
https://hugo-mrn10.github.io/e-ink-pomodoro/
```

---

### 2. Kobo (with NickelMenu)

1. Install [NickelMenu](https://pgaskin.net/NickelMenu/) if you haven't already (put `KoboRoot.tgz` in `.kobo/` and reboot).
2. *(Optional for offline use)* Connect your Kobo via USB and copy `index.html` to `.adds/timer/index.html`.
3. Open or create `.adds/nm/config` and add **one** of the lines below.
4. Safely eject your Kobo. **Focus Timer** will appear under NickelMenu.

**Offline (local file):**

```text
menu_item :main :Focus Timer :nickel_browser :modal:file:///mnt/onboard/.adds/timer/index.html
```

**Online (GitHub Pages):**

```text
menu_item :main :Focus Timer :nickel_browser :modal:https://hugo-mrn10.github.io/e-ink-pomodoro/
```

> **Note:** Keep `modal:` in the line above. On Kobo firmware `4.23.15505+`, launching the browser without `modal` hides the exit button unless you also add `menu_item :browser :Quit :nickel_misc :home` to your config. If `file://` behaves differently on your firmware version, use the online GitHub Pages line instead.

---

### 3. Kindle

- **Online (recommended):** Open the built-in browser (three-dot menu → **Web Browser** / **Experimental Browser**), go to `https://hugo-mrn10.github.io/e-ink-pomodoro/`, and bookmark it.
- **Offline (local file):** Copy `index.html` to the root of your Kindle drive via USB, then open `file:///mnt/us/index.html` in the browser (note the three slashes). On the Kindle browser, local `file://` pages cannot be bookmarked and JavaScript/storage support is limited (ES5 works, session-only storage).

---

### 4. PocketBook

- **Online (simple):** Open the **Browser** app, go to `https://hugo-mrn10.github.io/e-ink-pomodoro/`, and bookmark it. Avoid opening `index.html` in the e-book reader app, which only handles basic static HTML without running the timer script.
- **Optional app shortcut (community method, may vary by firmware):** Create a text file named `FocusTimer.app` inside the `/applications` folder on internal memory with the content below:

```sh
#!/bin/sh
exec /ebrmain/bin/webbrowser.sh -platform PocketBook https://hugo-mrn10.github.io/e-ink-pomodoro/
```

---

### 5. Android E-Readers (Onyx Boox, etc.)

- **Online:** Open `https://hugo-mrn10.github.io/e-ink-pomodoro/` in the built-in browser (e.g., NeoBrowser on Boox) or any browser like Chrome, Firefox, or Brave, then bookmark it or use **Add to Home Screen**.
- **Offline (local file):** Copy `index.html` to internal storage (for example, `Documents/index.html`) and open it with a browser via `file://` (grant storage permission if prompted). To create a home-screen shortcut for a *local* HTML file, use a browser that supports it (such as Firefox, Opera, or Brave) or a file manager shortcut (e.g., Total Commander), since Chrome disables "Add to Home Screen" on `file://` URLs.

---

### 6. Other E-Readers (Tolino, Vivlio, Nook, etc.)

Open the built-in web browser, navigate to `https://hugo-mrn10.github.io/e-ink-pomodoro/`, and bookmark it. Local `file://` and JavaScript behavior vary between models and firmware, so the GitHub Pages link is the most reliable option.

---

## Usage

- **Play / Pause:** Start or pause the current session.
- **Skip:** Jump straight to the next session (`50:00 Focus` or `10:00 Break`).
- Remaining time is computed from the real clock (`Date.getTime()`), so the timer catches up automatically when the e-reader wakes from sleep.

> **Tip:** Disable auto-sleep in your e-reader settings if you want the timer to stay visible throughout your session.
