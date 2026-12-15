# Morse Mo — Pocket Telegraph Station

**Type a message. Watch it flash and beep in Morse code. Then send your own with the brass key.**

Morse Mo is a pocket telegraph station: a big signal lamp, a scrolling paper tape, and a brass telegraph key — plus a full Koch-method course so you can actually learn to copy Morse by ear. No API keys, no uploads, no account: the International (ITU) Morse code, timed to the standard, running entirely in your browser.

Morse Mo is MGL Project 48. The idea takes the classic ingredients every Morse trainer shares — the translator, the tap-key, the Koch lessons (LCWO.net, CW-Trainer) — and rebuilds them as one single-file studio in the Mountain Grey Lab style: lamp, key, tape and trainer on one screen, free to use offline.

**Live demo:** https://openx-mo.vercel.app/morse-mo/

![Morse Mo](screenshot.png)

## What it does

- **Send a message** — Type anything and press play: the lamp flashes and a WebAudio tone beeps in step, at true ITU timing (dit 1 unit, dah 3, letter gap 3, word gap 7). Speed 5–40 WPM, tone 400–900 Hz, volume control. The decoded text reveals letter by letter as its sound finishes, and the paper tape scrolls the signal underneath.
- **Telegraph key** — Hold the big brass key (mouse, touch, or Space bar) to send Morse yourself. Short tap = dit, long hold = dah. The key decodes live: letters appear as you finish them, words bank into history after a 7-unit gap.
- **Learn by ear — Koch method** — The method hams actually use: start with just K and M at full speed, add two letters per lesson as you master them (80% accuracy unlocks the next). 20 lessons covering the full alphabet, digits and punctuation.
- **Practice — listen & type** — A game round plays a letter, a two-letter group, or a word; type what you heard and keep your streak. Score and best streak persist on your device.
- **Reference chart** — The full A–Z, 0–9 and punctuation table. Tap any character to hear it.
- **History** — Every message you send, play or decode is logged with its dots and dashes.
- **Export & share** — A Morse poster PNG (your message in big dots and dashes), a share link (`#morse=…`) that replays the same message, and WAV audio export (Pro).

## Free vs Pro

| | Free | MGL Pro |
|---|---|---|
| Speed | 5–15 WPM | up to 40 WPM |
| Koch lessons | 1–2 | all 20 |
| Practice modes | Letters | + Groups, Words |
| History | last 12 | unlimited |
| Morse poster PNG | 1024px | 2048px |
| WAV audio export | — | Yes |

Pro keys are validated against the Mountain Grey Lab license endpoint (`https://openx-mo.vercel.app/api/pro/validate`); the key is stored per-device and revalidated on load (offline grace keeps Pro until a check succeeds). Checkout is Paddle (Monthly US$9.99 / Yearly US$88 / Lifetime US$166).

## Run it

Open `index.html` in any modern browser — no build step, no backend. The only external requests are Google Fonts and the Paddle checkout script.

## How it was built

Single self-contained `index.html`, zero dependencies. The timing engine encodes text into `{on, dur}` unit events and schedules them against the WebAudio clock; the lamp is driven by the same schedule so light and sound never drift. The tap-key classifies presses against a 2.2-unit threshold (adaptive to the WPM you set) and segments letters and words with 3- and 7-unit silence timers — the same gaps the standard defines. The WAV export synthesises 16-bit PCM directly from the event list (800 Hz tone, 5 ms ramps), no recording involved. The Koch course follows the classic LCWO lesson order.

## Honest notes

Morse code is real — the International (ITU) code, used by telegraph operators since the 1840s. This app sends no radio signals: the lamp and the tone are a simulation for learning and play. Nothing you type leaves the browser.

## Credits

Koch-method teaching follows the tradition of [LCWO.net](https://lcwo.net/) and the open-source [CW-Trainer](https://spasutto.github.io/cw-trainer/) — the lesson structure and the learn-by-ear idea, re-imagined as a single-file studio. Morse Mo shares no code with either.

## Support

These open-source Mo projects are built in the open and free to use.
If one of them saved you time or made you smile, you can support the next build:

**[Buy Me a Coffee — @whynotartmoney](https://buymeacoffee.com/whynotartmoney)**

Support is optional and never gates any feature — every project stays MIT-licensed and fully offline.
