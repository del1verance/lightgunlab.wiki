**Lightgun Lab** is native lightgun support for Unreal Engine 5.8 on Windows: USB auto-detection, **ammo-gated recoil**, two guns on one PC through Windows Raw Input, the Sinden tracking border, and MAME-compatible output emission for existing cabinet rigs — one plugin, zero content dependencies. Your game reports what happened (live round, dry fire, reload) and the plugin routes it to the right gun's hardware, so **recoil only ever means a live round** — an empty magazine clicks, exactly like a real arcade board. A startup picker finds your hardware, lets you test recoil and vibration per seat, and drops into an aim test range with a live six-round weapon. Hot-plug is live: yank a gun mid-session and its seat frees itself and tells your game; plug one in and it appears in the picker in place. Sinden and GUN4IR are validated end-to-end on real hardware; the remaining guns are built verbatim from vendor documentation and awaiting community test reports.

## What your gun can do

| Gun | Aim | Recoil | Vibration | Notes |
|---|---|---|---|---|
| [[Sinden]] | mouse cursor, per-device raw input | ✅ TCP via its own software | ⚠️ stand-in: its lightest feelable solenoid tap | Needs Sinden software ≥ V2.08a with the recoil server started. White tracking border drawn in-game; borderless fullscreen required. Bench-validated. |
| [[GUN4IR]] | mouse cursor, per-device raw input | ✅ serial (COM, 9600) | ✅ rumble motor (pulsed ×3) | Plug and play. Bench-validated, including two-gun play. |
| [[OpenFIRE]] | mouse cursor, per-device raw input | ✅ serial (COM, 9600) | ✅ rumble motor (pulsed ×3) | Live ammo counter on the gun's OLED. Built to spec, awaiting hardware reports. |
| [[Blamcon]] | mouse cursor, per-device raw input | ✅ serial (COM, 9600) | ✅ rumble motor | Built to vendor spec, awaiting hardware reports. |
| [[RS3 Reaper\|RS3-Reaper]] | mouse cursor, per-device raw input | ✅ serial (COM, 115200) | ✅ (`ZZ`) | Recoil needs its 24 V PSU. USB ID is community-sourced. Built to the official manual, awaiting reports. |
| [[GunCon 3\|GunCon-3]] | ✅ via the community driver's virtual mouse | — | — | Aim only: the gun has no recoil or rumble hardware. Needs the community Windows driver running. |
| [[Desktop mouse\|Desktop-Mouse]] | ✅ merged cursor (1P) / aim-only seat (2P) | — | — | The no-hardware fallback, and a valid P2. |
| Anything MAMEHooker knows | mouse cursor | via **[[Outputs mode\|Outputs-Mode]]** | via your rig | The game impersonates MAME's output system; your existing rig does the rest. |
| Unknown serial device | aim only | — | — | Listed in the picker, never auto-selected, never written to. Promote it with an ID override — see the [[FAQ]]. |

Every gun is auto-detected by USB VID/PID; two-player seats pre-fill from the hardware's own P1/P2 identity where the vendor encodes it. Detection details live on each gun's page.

## Pick your door

- **I own a gun and want to try it** → [[Try the Demo|Try-the-Demo]] — no Unreal required, just a zip and your gun.
- **I'm building a game** → [[Developer Quickstart|Developer-Quickstart]] — plugin in, gun kicking, in about ten minutes; then the [[Blueprint guides|Blueprint-01-Getting-the-Subsystem]] node by node.
- **Something's wrong** → [[Troubleshooting]] — symptom-first, with the log line that confirms each diagnosis.

For how the machine actually works — the ammo gate, game control, per-device routing, hot-plug — read [[Core Concepts|Core-Concepts]]. Full surface: [[API Reference|API-Reference]].
