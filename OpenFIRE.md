OpenFIRE is the open-source RP2040 lightgun firmware — successor lineage to IR-GUN4ALL — with solenoid, rumble, and an OLED that can show a live ammo counter. Serial gun: COM port for control, mouse for aim.

**Status: built to spec, awaiting community validation.** The backend is implemented verbatim from the [OpenFIRE firmware source](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware) (`OpenFIREserial.cpp`); what's still unconfirmed on real hardware is noted below. Own one? [[File a report|Try-the-Demo]] — the demo plus a log is all it takes.

## Detection

| What | Value |
|---|---|
| USB identity | VID `F143` (any PID) |
| Control channel | Its COM port, 9600 baud |
| Picker line | `OpenFIRE (COM6)` |

## Setup

Assemble and calibrate per the OpenFIRE project's own docs (board flash, its app, camera tuning). Once its COM port exists, the plugin needs nothing else running.

## Capabilities and feel

OpenFIRE speaks the MAMEHooker serial convention with `x` separators:

| Event | What the gun does | Command |
|---|---|---|
| Game control on / off | Own trigger recoil suppressed / restored | `S6` / `E` |
| Live round | Solenoid kick | `F0x2x1` — one pulse |
| Empty magazine | Authentic silence | — |
| Reload / damage / vibration | Rumble motor buzz | `F1x2x3` — three pulses (one is imperceptible; same bench finding as [[GUN4IR]]) |
| Ammo count | **Live counter on the gun's OLED** | `FDA<n>` on every **Set Ammo** (0–99) |

The OLED counter is the OpenFIRE-only treat: `ULightgunWeapon` calls **Set Ammo** on every fire and reload, so the gun's display tracks your magazine with zero extra work. Toggle with `bOpenFireAmmoDisplay` (default on).

## Open items (help wanted)

- **`FDA` value formatting** — the exact display formatting the firmware expects is the main thing awaiting hardware confirmation.
- USB PID range across board variants — VID `F143` is matched with any PID; reports of your enumerated VID/PID (the picker line shows them for unknowns) help tighten this.

## Healthy looks like

- Picker/options status: `OpenFIRE on COM6` (` (write errors)` appended if the port died).
- Range footer: `Aim locked to: OpenFIRE (COM6)`.
- Log: `P1 selected lightgun: OpenFIRE (COM6)` plus per-device correlation lines.

Serial guns share the same hot-plug behavior: replug on the same port reopens the link automatically; see [[Troubleshooting]] for the rest.
