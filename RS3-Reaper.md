The Retro Shooter RS3 Reaper is the recoil-heavy option — a proper slide kick driven by an external 24 V supply, plus side LEDs the game can light progressively. Serial gun with the richest empty/reload semantics of the family.

**Status: built to the official manual, awaiting community validation.** Implemented from the Retro Shooter manual's "External control COM command list". The USB ID is community-sourced — confirming it is the single most useful RS3 report. [[How to file one|Try-the-Demo]].

## Detection

| What | Value |
|---|---|
| USB identity | VID `0483` PID `5740` — community-sourced; the picker carries the note `USB ID match is community-sourced; confirm and pick manually if this is not an RS3.` |
| Control channel | Its COM port, **115200** baud (8N1), two-character commands |
| Picker line | `RS3 Reaper (COM8)` |

If your RS3 enumerates differently, pick it manually in the dropdown once and report the VID/PID from the log — or map it permanently with an ID override ([[FAQ]]).

## Setup

1. Plug in USB.
2. **Connect its 24 V PSU if you want recoil.** Aim and buttons work on USB power alone; the solenoid does not. "Recoil silent but everything else works" on an RS3 is the PSU, almost every time.

## Capabilities and feel

| Event | What the gun does | Command |
|---|---|---|
| Game control on / off | Own trigger recoil suppressed / restored | `ZS` / `ZX` |
| Live round | Slide kick + side-LED state | `Z5` by default — `Z1`–`Z5` are progressive side-LED states (Z5 = all lit), configurable via `RS3FireCommand` |
| Empty magazine | **`Z0` empty/reload state** — the RS3 is the one serial gun with explicit dry-fire feedback | `Z0` |
| Reload / damage / vibration | Vibration | `ZZ` |
| Ammo count | — | — |

The `Z1`–`Z5` ladder is a free game-feel dial: send lower states as the magazine empties (via **Play Gun Effect** with `Z1`…`Z4`, or set `RS3FireCommand` once) and the gun's LEDs become an ammo gauge.

## Healthy looks like

- Picker/options status: `RS3 Reaper on COM8` (` (write errors)` if the port died), with the community-sourced ID note underneath in the picker.
- Range footer: `Aim locked to: RS3 Reaper (COM8)`.
- Log: `P1 selected lightgun: RS3 Reaper (COM8)` plus per-device correlation lines.

Hot-plug behaves like every serial gun. Anything off: [[Troubleshooting]].
