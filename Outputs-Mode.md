Instead of (or alongside) driving guns directly, the game can impersonate MAME's output system — and every rig the community has ever wired to MAMEHooker, QMamehook, or Hook of the Reaper just works. This page is the wire-level truth plus setup for each consumer app. Ready-made configs ship in the repo's [`HookerConfigs/`](https://github.com/del1verance/lightgunlab/tree/main/HookerConfigs) folder.

## The two channels

Enable in the **Lightgun Options** panel (OUTPUTS EMISSION section) or via ini / **Set Outputs Enabled**:

| Channel | Protocol | Consumers |
|---|---|---|
| **MAME network outputs** (`bEnableTcpOutputs`) | TCP server on `127.0.0.1:8000` speaking MAME's exact network output format: greets each client with `mame_start = lightgunlab`, then streams `name = value` lines, **CR-terminated**; `mame_stop = 1` on quit. (Matches MAME's `src/osd/modules/output/network.cpp`.) | QMamehook, Hook of the Reaper, OutputHooker, Sinden software ≥ 2.08a |
| **MAME window messages** (`bEnableWindowMessageOutputs`) | The classic Win32 protocol: a hidden `MAMEOutput` window, registered broadcast messages (`MAMEOutputStart/Stop/UpdateState/Register/Unregister/GetIDString`), `WM_COPYDATA` id→name resolution — per MAME's `win32_output.cpp` and the MAME Interop SDK | Classic MAMEHooker 5.1 |

Both bind/broadcast **locally only** (the TCP server listens on loopback). Both can run at once. Network clients may connect before or after the game — reconnects get a fresh `mame_start` greeting.

**Recoil mode vs outputs**: independent switches. In **Outputs** mode the game leaves the gun's hardware alone (your rig owns it — the gun's own trigger recoil comes back) and just emits. In **Direct** mode outputs *still* emit when enabled, so a cabinet can flash lamps while the game drives the gun itself. See [[Core Concepts|Core-Concepts]].

## What the game emits

| Output | When | Value |
|---|---|---|
| `P{n}_CtmRecoil` | Every **live** shot | Pulses `1` then `0` (~50 ms later). **Never emitted on an empty magazine — that's the whole point.** |
| `P{n}_Ammo` | Whenever the count changes (**Set Ammo**) | The live round count |
| `P{n}_Damaged` | Player took a hit (**Notify Damaged**) | Pulses `1` then `0` |
| `P{n}_Life` | Whenever health changes (**Set Life**) | Current health |
| `mame_start = lightgunlab` | On client connect | The game name (`OutputsGameName`) |
| `mame_stop = 1` | On quit / outputs disable | |

Nothing is emitted for dry fire or reload — an empty gun stays silent on rigs too, and reload shows up as `P{n}_Ammo` jumping back to full.

**Seat prefix `P{n}_`**: in two-player mode both seats emit simultaneously and literally — seat 0 as `P1_*`, seat 1 as `P2_*` — so a dual-gun rig config wires both names. In single player the prefix is the `PlayerSlot` setting (default 1, range 1–4, for cab setups that call their only seat P3).

**The recoil name is configurable**: `RecoilOutputName` defaults to `CtmRecoil` (so `P1_CtmRecoil`), matching DemulShooter-style ini conventions the community already has on disk. Change it and every shipped `HookerConfigs` ini needs the same rename.

## Per-app setup

In-game first: recoil mode **Outputs**, then tick the channel your app uses. Then place the matching ini from `HookerConfigs/`:

| Your app | Tick in game | Where `lightgunlab.ini` goes | The `cmo`/`cmw` port number in the ini means |
|---|---|---|---|
| **QMamehook** | MAME network outputs (TCP :8000) | `%LOCALAPPDATA%\QMamehook\ini\lightgunlab.ini` | Detection order — first gun = `1`; leave as shipped |
| **Hook of the Reaper** | MAME network outputs (TCP :8000) | Its game-files folder | Pick the COM port in HOTR's own UI |
| **MAMEHooker 5.1** | MAME window-message outputs | MAMEHooker's `ini` folder | The **actual COM number** — edit every `1` in the file to your gun's COM port (e.g. `cmo 5`, `cmw 5` for COM5) |
| **Sinden software** (≥ V2.08a) | MAME network outputs (TCP :8000) | No ini — see below | n/a |

Pick the folder in `HookerConfigs/` matching **your gun**, copy its `lightgunlab.ini` to the location above, and start your hooker app before or after the game (network clients reconnect).

**The filename must match the game's `OutputsGameName` setting** (default `lightgunlab`) — hooker apps use the `mame_start` name to pick their `<name>.ini`. Rename the ini if you rename the game.

### Sinden software as the consumer

The Sinden software can consume the game's network outputs itself — no hooker app in the middle. Append the single line from `HookerConfigs/Sinden/RecoilOutputsGamesList_entry.txt` to `RecoilOutputsGamesList.ini` in your Sinden software folder, enable the outputs client on its **recoil outputs** tab, and tick MAME network outputs in the game.

(Direct mode is still the simpler Sinden path — the game then talks to Sinden's TCP recoil server itself and none of this is needed. Outputs mode earns its keep when the rig *already* runs everything through the software's outputs client.)

## Verifying the stream

- Log line on enable: `Outputs server listening on 127.0.0.1:8000 as 'lightgunlab'`; per client: `Outputs client connected from ...`.
- Bind failure (port taken): `Outputs server failed to bind 127.0.0.1:8000 (port in use?)` — change `OutputsTcpPort` (and your app's config) or free the port.
- Rawest possible check: connect a TCP client to `127.0.0.1:8000` yourself; you'll be greeted with `mame_start = lightgunlab` and see `P1_CtmRecoil = 1` / `= 0` per live shot. If the lines flow but nothing kicks, the problem is in the hooker app's ini — usually the port number column above.
