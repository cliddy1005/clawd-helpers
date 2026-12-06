---
name: clawd
description: Find and control Clawd, the touch-screen desk companion that shows Claude Code's status. Use when the user asks where Clawd is, whether it's connected, or to change its sound level, switch its view, turn its screen on or off, or play its birthday show.
---

Clawd is a small ESP32 desk companion with a 2" touch screen and a speaker. This plugin's hooks already keep its status light up to date; this skill is for checking on it and controlling it by hand.

Run every command through the helper, as one Bash command each:

```sh
sh "${CLAUDE_PLUGIN_ROOT}/bin/clawd" <command>
```

| Command | Does | Needs |
|---|---|---|
| `find` | Shows Clawd's USB port, its Wi-Fi address and IP, and its current state | – |
| `state` | Prints Clawd's state as JSON (`vol` 0–3, `snd`, `bl` backlight, `cc` status, `wifi`) | Wi-Fi |
| `volume 0\|1\|2\|3` | Sound off / low / medium / high (saved on Clawd) | Wi-Fi |
| `view next\|prev` | Swipes to the next or previous view | Wi-Fi or USB |
| `view eyes\|squish\|status\|clock\|photos\|info\|settings` | Jumps to a view. Swiping goes face (eyes) → Claude Code (status) → clock → photos → sound (settings); info is only reachable this way | Wi-Fi |
| `backlight on\|off` | Turns the screen light on or off | Wi-Fi |
| `birthday` | Plays the Happy Birthday show (it's loud) | Wi-Fi or USB |
| `send working\|waiting\|done\|idle [message]` | Shows a status by hand | Wi-Fi or USB |

Start with `find` when you don't know how Clawd is connected. Report what it says plainly: plugged in by USB, on Wi-Fi at an address, or not found.

If Clawd isn't found:
- Over USB it must be plugged into this computer with a USB-C **data** cable (some cables only charge).
- Over Wi-Fi it must have joined the home network. On first use it makes its own network `Clawd` (password `clawd1234`); joining that and opening `http://192.168.4.1/setup` lets the user enter their Wi-Fi details.
- If `clawd.local` doesn't resolve on their network, Clawd's sound (Settings) view shows its IP at the bottom. Run the commands with `CLAWD_HOST=<ip>` in front, and suggest the user `export CLAWD_HOST=<ip>` in their shell profile so the hooks use it too.
- USB can't change the volume, backlight or jump to a named view; say Wi-Fi is needed for those.

The volume command sets Clawd's own sound level. The Grove speaker board also has a small volume knob (turned with a screwdriver); for a speaker test while turning it, use the `clawd-test` skill.
