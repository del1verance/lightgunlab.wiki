GUN4IR is the DIY-kit IR gun with the most polished firmware in the hobby — and the simplest integration here: it enumerates as a COM port, aims as a mouse, and takes recoil commands over serial. **Fully bench-validated**, single- and two-player.

**Status: community-validated.** ✔ aim ✔ recoil ✔ rumble ✔ per-device reload ✔ two-gun play

## Detection

| What | Value |
|---|---|
| USB identity | VID `2341` (Arduino), PID in the `804x` block |
| Player hint | PIDs `8042`–`8045` map to P1–P4 (`8042`/`8043` are the community-documented P1/P2) |
| Control channel | Its COM port, 9600 baud |
| Picker line | `GUN4IR (P1, COM5)` — or, for PIDs outside the hinted range, `GUN4IR (COM5, PID 8046)` |

The whole `804x` block is accepted because firmware revisions differ: the bench gun enumerated as PID `8046`, which the community docs don't list. If your build carries IDs outside the block entirely, add an override — see the [[FAQ]].

## Setup

Nothing beyond the gun's own: assemble and calibrate per the official GUN4IR guide (IR LED bar, its configuration app, camera tuning). Once Windows shows its COM port, the plugin takes it from there — no drivers, no companion software running.

## Capabilities and feel

Commands are from the official User Guide v1.2 (pp. 20–21), format `F<chan>.<state>.<val>` — state 0/1/2 = off/on/pulses, val = strength (on) or pulse *count* (pulse mode).

| Event | What the gun does | Command |
|---|---|---|
| Game control on / off | Own trigger recoil suppressed / restored | `S6` / `E` |
| Live round | Solenoid kick | `F0.2.1` — one pulse, one kick (the solenoid is pulse-only in firmware) |
| Empty magazine | Authentic silence | — |
| Reload / damage / vibration | Rumble motor buzz | `F1.2.3` — three pulses |
| Ammo count | — (no display hardware) | — |

Why three rumble pulses: **one rumble pulse is physically imperceptible** (bench, 2026-08-15) — the motor barely twitches before the pulse ends. One *solenoid* pulse is a proper kick, so fire stays single-pulse. If a gun has no rumble motor fitted, the command is simply ignored — no errors, just nothing.

## Quirks worth knowing

- **Buttons as keyboard keys.** GUN4IR maps its extra buttons to keyboard keys by default. The plugin routes raw *keyboard* input per-device too, so those buttons still reload only their own player in two-player — this is why the reload isolation works at all.
- **Offscreen shots snap to a corner.** The firmware reports an offscreen trigger pull as a click snapped to a screen corner (lower-left by default). The range treats any extreme-corner click (within 12 px) as an offscreen reload — so "shoot the floor to reload" works exactly like the arcade.
- **Seat pre-fill.** A P2-PID gun (`8043`) lands in the P2 seat automatically when the picker opens in two-player mode.

## Healthy looks like

- Picker/options status: `GUN4IR on COM5` — with ` (write errors)` appended if the port went bad (see hot-plug below).
- Range footer: `Aim locked to: GUN4IR (P1, COM5)` over `P1: 1 mouse / 1 kbd`.
- Log: `P1 selected lightgun: GUN4IR (P1, COM5)`, then per-device correlation lines like `Raw input: mouse 0000ABCD -> P1 (usb parent) [\\?\HID#VID_2341&PID_8046...]`.

Yank it and replug it on the same port and the serial link reopens automatically (`P1 backend unhealthy after replug - reopening COM5`); replug on a *different* port re-seats you by physical identity. Anything stranger: [[Troubleshooting]].
