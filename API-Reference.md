The complete Blueprint-visible surface, grouped as in the headers. *Pure* = no exec pins. Every call is safe with no gun selected (it does nothing rather than erroring). Generated from `LightgunSubsystem.h`, `LightgunWeapon.h`, `LightgunTypes.h`, `SindenBorderWidget.h` at the commit in the footer.

## ULightgunSubsystem

Get it with **Get LightgunSubsystem** ([[guide 1|Blueprint-01-Getting-the-Subsystem]]). The 1P nodes are shorthand for seat 0; `...For Player` twins take `Player Index` (0 or 1).

### Detection and selection

| Node | Signature | Does |
|---|---|---|
| **Scan For Lightguns** | `()` | Full USB rescan; re-seats players on their same physical guns; fires the change events. Hot-plug calls this for you (debounced). |
| **Get Detected Guns** | `() → Detected Lightgun[]` *pure* | The current list. Indices shift across rescans — treat them as transient, re-read after **On Detected Guns Changed**. |
| **Select Gun By Index** | `(Index) → bool` | 1P shorthand for **Select Gun For Player** (0, Index). |
| **Select Mouse Only** | `()` | 1P: classic merged-cursor mouse play, no gun. |
| **Has Active Gun** / **Has Active Gun For Player** | `(…) → bool` *pure* | A gun (not mouse) holds the seat. |
| **Get Active Gun** / **Get Active Gun For Player** | `(…) → Detected Lightgun` *pure* | The seat's gun; a default-initialized struct (`Model` = None) if none. |
| **Get Status Summary** / **Get Status Summary For Player** | `(…) → String` *pure* | The human status line the panels show — backend state, detection notes, last error. Multi-line. |

### Two players

| Node | Signature | Does |
|---|---|---|
| **Set Two Player Mode** | `(Enabled)` | Switches modes; persists. Leaving 2P tears down seat 1's backend and stops the raw router. |
| **Is Two Player Mode** | `() → bool` *pure* | |
| **Select Gun For Player** | `(Player Index, Index) → bool` | Seats a detected gun. Refuses (false) the gun the other seat holds. Reselecting the same healthy gun is a no-op (never churns backends). Unknown-serial devices seat as aim-only. Seizes game control immediately. Persists the pick. |
| **Select Mouse For Player** | `(Player Index)` | Seat 0: legacy mouse-only. Seat 1: the aim-only desktop-mouse pick. |
| **Is Player Desktop Mouse** | `(Player Index) → bool` *pure* | True when the seat's pick is the aim-only desktop mouse. |
| **Swap Players** | `()` | 2P only: swaps seats wholesale — guns, backends, control state — reconnecting nothing. The fix for "wrong gun kicks". |
| **Start Range Session** ⁺ | `()` | What the picker's confirm calls: game control for every active seat + raw router start/stop to match the session. A custom picker's confirm ends with this ([[guide 5|Blueprint-05-Host-Game-Confirm]]). |
| **Get Aim For Player** ⁺ | `(Player Index) → bool, Out Desktop Px` *pure* | Latest per-device aim in desktop pixels; false until the seat's device has aimed this session. Cleared when the session stops. |

⁺ Blueprint-exposed on `main` since commit `42ffe9d` (next release); C++-only in the v1.0.2 binaries. *Still C++ only*: `GetRawRouter()` — the native router delegates for C++ consumers ([[guide 6|Blueprint-06-Two-Players]]).

### Control lifecycle

| Node | Does |
|---|---|
| **Begin Game Control** / **Begin Game Control For Player** | Seize the gun's feedback channel (its own trigger recoil goes silent). Called automatically at selection and confirm; only acts in Direct mode. |
| **End Game Control** / **End Game Control For Player** | Hand control back. Automatic on teardown/shutdown/mode change, crash-guarded. |

### Game events (the ammo gate is *your* job)

| Node | Does | Outputs emitted |
|---|---|---|
| **Fire Recoil** / **For Player** | A live round: solenoid kick (re-enters control if needed) | `P{n}_CtmRecoil` pulse |
| **Notify Empty** / **For Player** | Dry fire: no kick — RS3 `Z0`, Sinden soft clunk, silence elsewhere | none, deliberately |
| **Notify Reloaded** / **For Player** | Reload feel: rumble buzz / Sinden lightest tap — never a kick | none (`P{n}_Ammo` tells the story) |
| **Set Ammo** / **For Player** | `(Count)` — live count to outputs + OpenFIRE OLED | `P{n}_Ammo` |
| **Set Life** / **For Player** | `(Value)` — no gun hardware reacts today | `P{n}_Life` |
| **Notify Damaged** / **For Player** | Rumble pulse + damage output | `P{n}_Damaged` pulse |
| **Rumble Pulse** / **For Player** | Just the buzz, no output | none |
| **Play Gun Effect** / **For Player** | `(Effect)` — raw command passthrough, e.g. Sinden `T2200` ([[guide 7|Blueprint-07-Feedback-Beyond-Recoil]]) | none |
| **Test Fire** / **Test Fire For Player** | Enter control if needed + one kick (the picker's *Test recoil*) | `P{n}_CtmRecoil` pulse |
| **Test Vibration For Player** | Enter control if needed + one buzz (Sinden: lightest tap) | none |

### Options

| Node | Does |
|---|---|
| **Set Recoil Mode** / **Get Recoil Mode** *pure* | Direct / Outputs / Disabled. Leaving Direct releases game control. Persists. |
| **Set Recoil Strength** | 0–10, clamped; live-pushed to in-control Sindens (`N<n>`). Persists. |
| **Set Outputs Enabled** | `(b Tcp, b Window Messages)` — starts/stops the [[outputs servers|Outputs-Mode]] immediately. Persists. |
| **Set Border Visible** / **Is Border Visible** *pure* | Sinden border on/off (topmost overlay). |
| **Set Border Percents** | `(White Percent, Black Percent)` — clamped 0.5–8 / 0–10, applied live. Persists. |
| **Save Settings** | Persists the whole current settings state to the user config. |

### UI

| Node | Does |
|---|---|
| **Show Startup Panel** | The gun picker (idempotent — won't double-add). |
| **Show Options Panel** | Gun/mode/strength/border/outputs card. |
| **Show Calibration Screen** | The aim test range, rebuilt fresh each call. Does *not* start raw routing by itself — that's confirm's job. |

### Events (BlueprintAssignable — bind with **Bind Event to …**)

| Event | Payload | Fires when |
|---|---|---|
| **On Status Changed** | — | Any selection/status change. Cheap catch-all for status UI. |
| **On Detected Guns Changed** | — | The detected list changed (hot-plug or rescan). Repopulate gun lists. |
| **On Gun Connected** | `Gun` | A gun arrived mid-session (per gun, after the debounced rescan). |
| **On Gun Disconnected** | `Gun`, `Player Index` | A gun vanished. `Player Index` = its seat, or -1 if unassigned. Seat already freed, backend already down. The host-game hook — [[guide 4|Blueprint-04-Pause-on-Disconnect]]. |
| **On Gun Aim** ⁺ | `Player Index`, `Desktop Px` | Per-device aim while a gun session runs. Desktop pixels — convert with **Absolute to Local** ([[guide 6|Blueprint-06-Two-Players]]). |
| **On Gun Trigger Pulled** ⁺ | `Player Index`, `Desktop Px` | Trigger on the player's own device; position = press-time aim. |
| **On Gun Reload Requested** ⁺ | `Player Index`, `Reason` | Non-trigger gun button or correlated key (desk keyboard → P1). |

⁺ On `main` since commit `42ffe9d` (next release); absent from the v1.0.2 binaries.

## ULightgunWeapon

Construct + **Initialize** and it's live ([[guide 3|Blueprint-03-Complete-Gun]]).

| Member | Signature | Does |
|---|---|---|
| **Initialize** | `(In Subsystem, In Player Index = 0)` | Bind to a seat; fill mag; push count; broadcast **On Ammo Changed**. |
| **Try Fire** | `() → bool` | Live: spend + **Fire Recoil For Player** + **Set Ammo For Player**, true. Empty: **Notify Empty For Player** + **On Dry Fire**, false. |
| **Reload** | `()` | Refill + **Notify Reloaded For Player** + **On Reloaded**. |
| **Get Ammo** / **Get Magazine Size** / **Is Empty** | *pure* | |
| `Magazine Size` | int, default 6, clamp 1–99 | Per-instance editable. |
| **On Ammo Changed** | `Ammo` | Every spend, reload, and once from Initialize. |
| **On Dry Fire** / **On Reloaded** | — | |

## ULightgunBorderWidget

| Member | Does |
|---|---|
| **Set Percents** | `(In White Percent, In Black Percent)` — frame thickness as % of screen height. (Normally driven for you via **Set Border Percents** on the subsystem.) |

## Types

**`Detected Lightgun`** (break with **Break DetectedLightgun**): `Model`, `Display Name`, `Com Port` (empty for Sinden), `Vid`, `Pid`, `Player Hint` (1-based, from vendor PID where encoded), `Recoil Capable`, `Detection Note`, `Raw Input Mouse Path`, `Usb Composite Parent Id` — field meanings in [[guide 6|Blueprint-06-Two-Players]].

**`ELightgunModel`**: None / Mouse only · GUN4IR · OpenFIRE · Blamcon · Retro Shooter RS3 Reaper · Sinden · GunCon 3 · Unknown serial device. (**Switch on ELightgunModel** for branching.)

**`ERecoilMode`**: Direct (game controls the gun) · Outputs (MAMEHooker/QMamehook rig controls the gun) · Disabled.

**`Lightgun Id Override`**: `Vid`, `Pid`, `Model` — the [[FAQ]] recipe for unknown hardware.
