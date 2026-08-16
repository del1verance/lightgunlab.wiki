Blamcon is the commercial plug-and-play IR gun with published serial commands — the vendor documents its protocol openly, which made this backend a straight transcription.

**Status: built to vendor spec, awaiting community validation.** Implemented verbatim from [Blamcon's serial command docs](https://blamcon.com/get-started-with-blamcon/serial-commands/). Own one? [[File a report|Try-the-Demo]].

## Detection

| What | Value |
|---|---|
| USB identity | VID `3673` (any PID) |
| Control channel | Its COM port, 9600 baud |
| Picker line | `Blamcon (COM7)` |

## Setup

Whatever the vendor's own setup asks for (their software for calibration); the plugin itself needs nothing beyond the COM port existing. No companion app has to be running during play.

## Capabilities and feel

| Event | What the gun does | Command |
|---|---|---|
| Game control on / off | Own trigger recoil suppressed / restored | `SM.6.1` / `ES` |
| Live round | Solenoid kick | `FB.0.1` |
| Empty magazine | Authentic silence | — |
| Reload / damage / vibration | Rumble motor pulse | `FB.1.1` |
| Ammo count | — (a future Blamcon counter is anticipated in the backend, nothing emitted today) | — |

## Healthy looks like

- Picker/options status: `Blamcon on COM7` (` (write errors)` if the port died).
- Range footer: `Aim locked to: Blamcon (COM7)`.
- Log: `P1 selected lightgun: Blamcon (COM7)` plus per-device correlation lines.

Hot-plug behaves like every serial gun (auto-reopen on same-port replug). Anything off: [[Troubleshooting]].
