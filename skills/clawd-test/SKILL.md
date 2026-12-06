---
name: clawd-test
description: Test Clawd, the touch-screen desk companion - its status light, alerts and speaker. Use when the user wants to check Clawd works, test or adjust its speaker volume knob, hear test chimes, or fix a buzz or whine from the speaker.
---

Run the helper as `sh "${CLAUDE_PLUGIN_ROOT}/bin/clawd" <command>`. First run `find` to see how Clawd is connected; if it isn't found, follow the `clawd` skill's advice.

## Status light and alerts

Send each state with a short pause, telling the user what to expect on the screen:

| Command | Clawd shows |
|---|---|
| `send idle "Test"` | Blue dot |
| `send working "Test"` | Pulsing amber dot |
| `send waiting "This is a test alert"` | Full-screen "Claude needs you" with a chime; tap the screen to dismiss |
| `send done "Test"` | Green dot, done chime and a happy squish |

Finish with `send idle "Test finished"`.

## Speaker test (turning the volume knob)

`chime [SECONDS]` plays the "needs you" chime every 3 seconds (default 60), then returns Clawd to idle. Run it **in the background** so the user can say stop. When they do, stop the background task, then run `send idle "Chime test stopped"` to clear the alert (the helper also does this itself when it's interrupted, but a forced stop can skip that).

Before starting, check `state`: if `vol` is 0 or `snd` is false, Clawd is muted. Ask before changing it, then `volume 3`.

Tell the user:
- The knob is the small potentiometer on the Grove speaker board; a small screwdriver turns it.
- Set the knob with Clawd's own level on High (`volume 3`), so Low and Medium still sound right.
- No sound at all with the screen showing the alert: check the speaker's yellow wire is on D7, red on 5V and black in the breadboard GND row.

## Buzz or whine

A high-pitched whine that comes and goes with the power source is almost always noise on the 5 V supply, which the speaker's amplifier picks up. The firmware already holds the speaker input at 0 V when quiet and stops the Wi-Fi radio's power-save bursts, so suggest, in this order:

1. A different charger: a good-brand phone charger or a power bank. Cheap chargers and USB sockets built into plugs are the usual cause. If it's silent on a power bank, the charger was the cause.
2. Capacitors on the breadboard: speaker red wire into a 5V row fed from the XIAO's 5V pin, with a 1000 µF capacitor (long leg + in 5V, striped side in GND) and a 100 nF capacitor across the 5V and GND rows. Unplug first.
3. Turning the speaker knob down softens it a little, but the noise comes in through the power, not the sound signal, so it rarely fixes it.

Ask whether the whine changes when the screen is touched or changes view: if so, the noise is from the board itself rather than the charger, and the capacitors are the fix.
