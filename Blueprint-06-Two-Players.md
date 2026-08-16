*Blueprint guide 6 of 9 · previous: [[Host-game confirm flow|Blueprint-05-Host-Game-Confirm]] · next: [[Feedback beyond recoil|Blueprint-07-Feedback-Beyond-Recoil]]*

Two guns, one PC. The subsystem thinks in **seats**: player 0 and player 1, each with its own gun, backend, control state, and outputs prefix. The whole 1P API you've used so far is shorthand for seat 0; everything has a **... For Player** twin.

## Reading what's plugged in

1. Drag off `Lightgun` → **Get Detected Guns** (pure; returns an array of `Detected Lightgun`).
2. **For Each Loop** over it; on each element, **Break DetectedLightgun**. The fields:

| Pin | Meaning |
|---|---|
| `Model` | Enum: GUN4IR, OpenFIRE, Blamcon, Retro Shooter RS3 Reaper, Sinden, GunCon 3, Unknown serial device… (**Switch on ELightgunModel** works nicely) |
| `Display Name` | The human line the picker shows — includes COM port / A-B tag; unique per physical gun |
| `Com Port` | e.g. `COM5`; empty for Sinden (driven via its software) |
| `Vid` / `Pid` | USB identity |
| `Player Hint` | 1-based seat the hardware claims for itself, where the vendor encodes it (GUN4IR P1/P2 PIDs, Sinden A/B) |
| `Recoil Capable` | False for GunCon 3, unknown serial, none |
| `Detection Note` | Warnings for the UI (e.g. "Sinden software is NOT running…") |
| `Raw Input Mouse Path` / `Usb Composite Parent Id` | Device-identity internals the router uses; useful only for diagnostics |

Bind **On Detected Guns Changed** to repopulate whatever UI you build from this — hot-plug changes the list mid-session.

## Seating players

1. **Set Two Player Mode** (`Enabled` = true). (The stock picker's *Two players* toggle does the same; leaving 2P tears down seat 1 and stops the router.)
2. **Select Gun For Player** — `Player Index` 0 or 1, `Index` into the detected array. Returns false if that physical gun is already the *other* player's (one device can never serve two seats) — surface the status line if so.
3. **Select Mouse For Player** (`Player Index` = 1) seats the desktop mouse as an aim-only P2 ([[Desktop mouse|Desktop-Mouse]]).
4. Confirm through the stock picker so routing starts ([[guide 5|Blueprint-05-Host-Game-Confirm]] explains why). Seats you set programmatically pre-fill its dropdowns.

Useful pures, all taking `Player Index`: **Is Two Player Mode**, **Has Active Gun For Player**, **Get Active Gun For Player**, **Is Player Desktop Mouse**, **Get Status Summary For Player**.

## The `...For Player` event family

Every game event from guides 2–3, addressed to a seat: **Fire Recoil For Player**, **Notify Empty For Player**, **Notify Reloaded For Player**, **Set Ammo For Player**, **Set Life For Player**, **Notify Damaged For Player**, **Rumble Pulse For Player**, **Play Gun Effect For Player**, **Test Fire For Player**, **Test Vibration For Player**.

You'll rarely call them raw: construct **two** `ULightgunWeapon`s ([[guide 3|Blueprint-03-Complete-Gun]]), one with `In Player Index` = 0 and one with = 1, and each weapon addresses its own seat — two magazines, two dry-fire states, two OLED counters. Outputs emit per seat as `P1_*` / `P2_*` ([[Outputs mode|Outputs-Mode]]).

## Swap

**Swap Players** exchanges the two seats wholesale — guns, backends, control state — without reconnecting anything. It exists because hardware can't always be told apart: two identical guns get a stable-order guess, and the Sinden software's A/B assignment may not match who's holding which gun. The range exposes it as the *Swap P1 ↔ P2* button (pressed by shooting it); put it in your own pause menu too — one node, instant fix.

## Per-player input in Blueprint

*(Blueprint-exposed on `main` since commit `42ffe9d`, shipping with the next release — on v1.0.2 binaries only the C++ router at the end of this section exists.)*

The per-device **input streams** — which gun is aiming where, whose trigger pulled — mirror onto three BlueprintAssignable subsystem events while a gun session runs (after confirm / **Start Range Session**; mouse-only 1P streams nothing and keeps normal input):

| Bind node | Payload | Fires |
|---|---|---|
| **Bind Event to On Gun Aim** | `Player Index`, `Desktop Px` | Every aim movement of that player's own device |
| **Bind Event to On Gun Trigger Pulled** | `Player Index`, `Desktop Px` | Trigger (left button) on that player's device; position = the aim at press time |
| **Bind Event to On Gun Reload Requested** | `Player Index`, `Reason` | Any non-trigger gun button, or a correlated keyboard key (desk keyboard → P1) |

Positions are **desktop pixels** (Slate absolute space). In a fullscreen HUD widget, convert with **Absolute to Local** (`Geometry` = **Get Cached Geometry**, `Absolute Coordinate` = `Desktop Px`) and you have widget-space crosshair coordinates — the same conversion the plugin's own range does.

Prefer polling over a per-move event? **Get Aim For Player** (`Player Index`, pure) returns `Return Value` (has this seat's device aimed yet this session) plus `Out Desktop Px` — the latest cached aim, cleared when the session stops. Ideal for a Tick-driven crosshair.

A complete 2P gameplay screen is then: **On Gun Aim** → move that player's crosshair widget · **On Gun Trigger Pulled** → that player's weapon **Try Fire** ([[guide 3|Blueprint-03-Complete-Gun]]) with the converted position feeding your hit test · **On Gun Reload Requested** → that player's **Reload**.

For C++ consumers, the router's native delegates remain the direct line:

```cpp
if (TSharedPtr<FLightgunRawInputRouter> Router = LG->GetRawRouter())
{
    Router->OnAim.AddUObject(this, &AMyGameMode::HandleAim);         // (PlayerIndex, DesktopPx)
    Router->OnTrigger.AddUObject(this, &AMyGameMode::HandleTrigger); // (PlayerIndex, DesktopPx)
    Router->OnReload.AddUObject(this, &AMyGameMode::HandleReload);   // (PlayerIndex, Reason)
}
```

## Seat numbering trivia that will bite someone

Outputs seat prefixes: in 2P they're literal — seat 0 emits `P1_*`, seat 1 emits `P2_*`. In 1P the prefix follows the `PlayerSlot` setting (default 1, range 1–4), for cab setups that call their only seat P3. Details in [[Outputs mode|Outputs-Mode]].
