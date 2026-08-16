The Namco GunCon 3 — the PS3-era gun — works on Windows through a community driver, and through Lightgun Lab as an **aim-only** pick: the gun has no recoil or rumble hardware, so the ammo gate simply runs its silent paths. What makes it interesting technically is that its aim arrives on a *virtual* mouse the driver creates, and the plugin's router adopts that device at runtime.

**Status: built from the driver project's documentation, awaiting hardware validation.** Own one? [[File a report|Try-the-Demo]].

## Detection

| What | Value |
|---|---|
| USB identity | Namco VID `0B9A` PID `0800` — a vendor USB device (WinUSB via the community driver), not HID or COM |
| Control channel | none — aim only |
| Picker line | `GunCon 3 (aim only)` — two guns: `GunCon 3 A (aim only)` / `GunCon 3 B (aim only)` |
| Picker note | `Needs the community GunCon 3 Windows driver with its console app running (aim arrives on its virtual mouse). No recoil hardware.` |

Seatable in single player or either two-player seat; the **Test recoil** / **Test vibration** buttons grey out for it, correctly.

## Setup

1. Install **[gameotaku79/Guncon3Windows](https://github.com/gameotaku79/Guncon3Windows)** per its README — it provides the WinUSB driver and a calibration console.
2. Run its **`Guncon3Console.exe`** whenever you play — it reads the gun and feeds a TetherScript virtual mouse.
3. In its mapping, put the trigger on **`MOUSE.Left`** (per its README) so trigger pulls arrive as the left button.

(The in-progress [sonik-br/GunconUSB](https://github.com/sonik-br/GunconUSB) should route the same way once usable.)

## How aim routing works — "adopted" is normal

The physical GunCon 3 never appears as a mouse: Namco's USB IDs are on the vendor device, while aim arrives on the driver's **virtual mouse**, which carries none of them. No path, USB-parent, or VID/PID rule can match it. So the router does the one safe thing: a player whose gun aims through a virtual driver mouse is allowed to **adopt** an unmatched real absolute pointing device at runtime — and *only* such a player, so a spare gun on the desk can never steer someone it wasn't assigned to.

In practice: wave the gun once and the first unmatched absolute device that produces aim becomes the GunCon player's. You'll see it happen:

- Log: `Raw input: adopted virtual-driver mouse 0000ABCD for P1`
- Range footer: `P1: 1 mouse / 0 kbd (adopted unmatched aim source)`

That footer tag is the system working as designed, not a warning.

## Capabilities and feel

| Event | What the gun does |
|---|---|
| Live round / empty / reload / damage | Nothing physical — no solenoid, no motor. On-screen feedback (hit rings, pips, RELOAD prompt) carries the game feel. |
| Trigger | `MOUSE.Left` via the driver |
| Other buttons | Reload, if the driver maps them to mouse buttons or keyboard keys (per-device keyboard routing applies) |

Outputs still emit for this seat (`P{n}_Ammo` etc.), so a cabinet rig could add feedback hardware of its own via [[Outputs mode|Outputs-Mode]].

## Healthy looks like

- Picker/options status: `GunCon 3 (aim only)` with the driver note.
- Range footer: `Aim locked to: GunCon 3 (aim only)` + `P1: 1 mouse / 0 kbd (adopted unmatched aim source)` once you've waved it.
- Log: the adoption line above.

**Crosshair not moving?** The console app almost certainly isn't running (or the trigger isn't on `MOUSE.Left`). Full table: [[Troubleshooting]].
