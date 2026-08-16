Symptom first, then cause, fix, and the log line that confirms the diagnosis. Grab the log before anything else — it usually names the culprit outright.

## Where the log is

| Build | Path |
|---|---|
| Editor / PIE | `<YourProject>/Saved/Logs/<YourProject>.log` |
| Packaged Development | `<PackagedGame>/<YourProject>/Saved/Logs/<YourProject>.log` |
| **The demo** (Shipping, logging deliberately kept on) | `%LOCALAPPDATA%\LightgunLab\Saved\Logs\LightgunLab.log` |

All plugin lines are tagged `LogLightgunLab`. A healthy gun session reads: `Lightgun scan found N device(s)` → `P1 selected lightgun: ...` → `Raw input router started (hwnd ...)` → per-device `Raw input: mouse ... -> P1 (exact path | usb parent | vid/pid order) [...]`.

## The table

| Symptom | First suspect | Go to |
|---|---|---|
| Crosshair doesn't track the gun | Router didn't start, or the gun's aim source isn't running (Sinden software / GunCon 3 console) | [1](#1-crosshair-doesnt-track) |
| Aim works, recoil silent (Sinden) | The `tcpserver` launch arg, or recoil server not started | [2](#2-recoil-silent--sinden) |
| Aim works, recoil silent (serial guns) | Mode not Direct; port dead; RS3 without its 24 V PSU | [3](#3-recoil-silent--serial-guns) |
| Wrong gun kicks in two-player | Hardware A/B order guessed wrong | [4](#4-wrong-gun-kicks-2p) |
| Sinden border missing | Not borderless fullscreen, or auto-show off | [5](#5-border-missing) |
| Aim freezes in PIE | Editor captured the raw-input registration | [6](#6-aim-freezes-in-pie) |
| Rumble/vibration not felt | Below-threshold strength (Sinden) or no motor fitted | [7](#7-rumble-not-felt) |
| Gun not listed in the picker | Unknown USB IDs, or gun-side software missing | [8](#8-gun-not-listed) |
| Outputs rig does nothing | Channel not ticked, ini name/port mismatch | [9](#9-outputs-rig-silent) |
| Recoil fires on empty magazine | Your game called the wrong node | [10](#10-recoil-on-empty) |

---

### 1. Crosshair doesn't track

- **Router failed to start** — log says `Raw input router failed to start - gun aim will not track` or `Raw input router: no game window to target`; the range footer says `Raw input router NOT running - gun aim will not track`. Happens headless or when no game window exists yet; in a normal game window, re-confirm the picker. The range then falls back to merged-cursor aim, so *some* movement with any mouse plus a frozen gun points here.
- **Sinden: its software isn't running.** The software does the camera tracking — no software, no cursor at all. The picker warns: `Sinden software is NOT running - start it (aiming and recoil both need it).` Start it, calibrate, rescan.
- **GunCon 3: the driver console isn't running** (or trigger not mapped to `MOUSE.Left`). Aim arrives on the driver's virtual mouse — no console, no device. Healthy adoption logs `Raw input: adopted virtual-driver mouse ... for P1`; if it never appears, the driver side is down. See [[GunCon 3|GunCon-3]].
- **Aim is locked to the *other* device.** In a gun session, only the selected gun steers — a desk mouse deliberately does nothing in 1P. The footer names the owner: `Aim locked to: <gun>`. If you wanted mouse play, pick *Play with mouse only* in the picker.

### 2. Recoil silent — Sinden

Aim tracks, trigger clicks in-app, but no kick. In order of bench-confirmed likelihood:

1. **The software was launched with the `tcpserver` argument.** The server accepts TCP but dispatches into a dead gun reference and ignores everything, silently. In-app trigger recoil and the test box still work, which is what makes it maddening. **Fix: stop/start the recoil server from the recoil outputs tab (or its autostart checkbox); never the launch arg.**
2. **The recoil server simply isn't started.** Status line grows ` (recoil server not connected - start Sinden software / 'Start Recoil Server')`; log shows `Sinden recoil server not reachable yet: Connect to 127.0.0.1:13000 refused` repeating. Start it on the recoil outputs tab. The plugin reconnects by itself (3 s retry).
3. **The server is wedged from an earlier double-connection** (another app, or a killed session that reconnected repeatedly). One client is the law; once wedged, only restarting the Sinden software clears it. The plugin holds a single paced connection precisely so it never causes this — but it can inherit the wedge from someone else.
4. **Port mismatch** — `SindenTcpPort` (plugin) must equal `SindenTcpPort` in `Lightgun.exe.config`. Log line 2's `refused` with the software clearly running suggests this.
5. Recoil mode isn't **Direct**, or strength is 0 — check the options panel.

The healthy line: `Connected to Sinden recoil server 127.0.0.1:13000`. Fresh-boot fact, already handled: new software instances boot with recoil master off; the plugin sends `J1` on takeover, so this is never your bug — but a *third-party* sender that skips `J1` will see exactly the silent-ignore symptom.

### 3. Recoil silent — serial guns

- **Mode** — options panel, recoil mode **Direct**?
- **Port health** — status line ends with ` (write errors)` and log shows the selection, then failures. Another app holding the COM port (vendor config tool open?) blocks writes: `Backend init failed for <gun>: ...` at selection time is the loud version. Close the other app, reselect (or replug — hot-plug reopens: `P1 backend unhealthy after replug - reopening COM5`).
- **RS3 Reaper: the 24 V PSU.** USB runs aim and buttons; the solenoid needs its own supply. Silent slide + working everything-else = PSU, almost every time. See [[RS3 Reaper|RS3-Reaper]].
- **Wrong model mapped** — a `user mapping` override pointing the wrong dialect at a gun sends commands its firmware ignores. Re-check your `IdOverrides` entry against the picker line.

### 4. Wrong gun kicks (2P)

Two identical guns, or two Sindens: hardware can't always say who's who, so the plugin guesses (stable order; Sinden by A/B PID models) and gives you the fix as a button: shoot **Swap P1 ↔ P2** on the range — it swaps seats wholesale, no reconnects, log confirms `Swapped P1 and P2 assignments`. The picker's note says the same. For Sinden pairs specifically: the TCP prefix follows the *software's* A/B assignment, which you can't see from outside — Swap is the designed answer, not a workaround.

### 5. Border missing

- **Not borderless fullscreen.** Exclusive fullscreen or a decorated window breaks the overlay (and Sinden aim generally). Fix the window mode first.
- `bBorderAutoShow` off, or border toggled off in options — **Set Border Visible** / the options checkbox brings it back.
- No Sinden selected: the border follows *selections* after the picker (and mere *detection* while the picker is up, so you can aim at it). If your custom UI replaced the picker, call **Set Border Visible** yourself — [[guide 8|Blueprint-08-Reskinning-Panels]].
- White/black percents at extremes — reset to 2 / 3.

### 6. Aim freezes in PIE

The editor's high-precision mouse mode replaces the process-wide raw-input registration whenever a click lands on editor chrome (easy to do right after a gun wanders offscreen). The router notices and re-registers — on window re-activation and a 250 ms watchdog — logging `Raw input registration was replaced elsewhere; re-asserting` once per episode. If aim stutters or freezes in PIE: click back into the game viewport and it recovers on its own; prefer **Standalone** (or New Editor Window with focus kept) for real gun testing, and treat packaged builds as truth. This is an editor-capture artifact, not a shipping bug.

### 7. Rumble not felt

- **Sinden**: `U1`/`U2` are physically below the solenoid's actuation threshold — the command lands, nothing moves. Raise `SindenVibrationStrength` (default 3). Remember its "vibration" is a solenoid tap by design; it will never feel like a motor.
- **GUN4IR / OpenFIRE**: a *single* rumble pulse is imperceptible — the plugin already sends 3-pulse buzzes, so if you're sending your own via **Play Gun Effect**, pulse in threes too.
- **No motor fitted** (common on DIY builds): the command is ignored, silently, by design. The picker's *Test vibration* button is the quick hardware truth-teller.

### 8. Gun not listed

- **Unknown USB IDs**: the gun appears as `Unknown serial device (COMx, VID xxxx PID xxxx)` — pickable as aim-only, never auto-selected. Map it properly with an `IdOverrides` entry ([[FAQ]]) and it becomes a first-class citizen of that model.
- **Sinden absent entirely**: its HID mouse only enumerates properly with the gun plugged in; the software check is separate. Replug, then Rescan (hot-plug usually beats you to it: `Gun connected: ...`).
- **GunCon 3 absent**: the driver isn't installed — detection looks for Namco `0B9A:0800` as a present USB device, which only exists with the WinUSB driver bound.
- Scan evidence: `Lightgun scan found N device(s)` — if N is right but the model is wrong, it's an ID-table issue; report VID/PID.

### 9. Outputs rig silent

Work the chain: game emits → app consumes → device reacts.

1. Channel ticked? (options → OUTPUTS EMISSION). Log: `Outputs server listening on 127.0.0.1:8000 as 'lightgunlab'`.
2. Client connected? `Outputs client connected from ...` — absent means the app isn't pointed at :8000 (or the window-message app expected the other channel).
3. Ini name = `OutputsGameName`? The app picks `lightgunlab.ini` by the `mame_start` name — renames must match.
4. The `cmo`/`cmw` port column in [[Outputs mode|Outputs-Mode]] — MAMEHooker 5.1 wants the real COM number; QMamehook wants detection order.
5. Port collision: `Outputs server failed to bind 127.0.0.1:8000 (port in use?)`.
6. Live shots only: `P{n}_CtmRecoil` never fires on empty — if your test is dry-firing, that silence is correct.

### 10. Recoil on empty

Not a plugin state — it has no idea what your magazine holds. Somewhere your game calls **Fire Recoil** on the dry path instead of **Notify Empty** (or bypasses **Try Fire**'s return). Revisit the contract in [[guide 2|Blueprint-02-First-Recoil]]. The plugin's own weapon (**Try Fire**) cannot do this.

---

Still stuck? [Open an issue](https://github.com/del1verance/lightgunlab/issues) with the log attached — [[Try the Demo|Try-the-Demo]] describes what a useful report contains.
