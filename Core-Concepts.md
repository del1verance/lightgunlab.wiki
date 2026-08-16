How the machine works. Everything here is behavior of the shipping code, not aspiration.

## The ammo gate

The plugin never decides whether a shot was live — your game does, and the plugin routes the consequence:

- **Fire Recoil** — a live round left the barrel: solenoid kick (or slide), and the `P{n}_CtmRecoil` output pulses.
- **Notify Empty** — hammer down on an empty magazine: **no recoil, no recoil output**. The RS3 gets its `Z0` empty state, the Sinden its soft empty-chamber clunk (`U4` by default), everything else stays authentically silent.
- **Notify Reloaded** — magazine refilled: the rumble motor buzzes on guns that have one; the Sinden marks it with its lightest feelable solenoid tap. **Never the solenoid as a kick** — recoil only ever means a live round. No output is emitted either; rigs see `P{n}_Ammo` jump back to full instead.
- **Set Ammo** — feeds the `P{n}_Ammo` output and the OpenFIRE OLED counter.

`ULightgunWeapon` packages this contract (magazine, **Try Fire**, **Reload**, delegates) so most games never call the raw events themselves — [[guide 3|Blueprint-03-Complete-Gun]].

## Game control lifecycle

A gun out of the box fires its own recoil on every trigger pull. That's wrong for an ammo-gated game, so the plugin **seizes the feedback channel**: `EnterGameControl` sends the gun's takeover command (`S6` / `SM.6.1` / `ZS` serial; `K0` Sinden), after which the gun kicks only when told. `ReleaseGameControl` hands it back (`E` / `ES` / `ZX` / `K1`).

When it happens:

- **Seize at selection.** The moment a gun is picked (picker, options panel, or **Select Gun For Player**), control is entered — deliberately early, so the takeover handshake drains through the paced command queue long before the first shot.
- **Seize again at confirm.** The picker's confirm calls `StartRangeSession()`, which re-enters control for every active seat and starts aim routing.
- **Self-healing.** **Fire Recoil** re-enters control first if something dropped it.
- **Release on the way out**: teardown, gun switch, leaving two-player mode, switching recoil mode away from Direct, and subsystem shutdown — all release, crash-guarded, so your gun never stays hostage. On shutdown the release commands are flushed before sockets and ports close.

## Recoil modes

| Mode | Gun hardware | Outputs emission |
|---|---|---|
| **Direct** (default) | The game drives the gun itself over serial/TCP | still emitted when enabled |
| **Outputs** | Untouched — your MAMEHooker/QMamehook/HOTR rig drives it | emitted |
| **Disabled** | Untouched | still emitted when enabled |

Two independent switches, in other words: recoil mode gates the *direct hardware channel*, while the outputs servers ([[Outputs Mode|Outputs-Mode]]) emit whenever they're enabled, in every mode. Switching away from Direct releases game control so the gun's own trigger recoil comes back.

## One Sinden TCP connection, ever

The Sinden recoil server tolerates exactly one client: a second connection, or reconnect churn, wedges it until the software restarts. The plugin therefore keeps **one process-wide, paced connection** for the whole session — both players ride it with `1`/`2` command prefixes, and reselects, swaps, and mode switches never close the socket. Commands are paced 200 ms apart (`SindenCommandGapMs`), and queued runs of single fires collapse into gun-paced `T` bursts so rapid fire is lossless. The full story, including the bench-confirmed failure modes, is on the [[Sinden]] page.

## Per-device aim: routing and adoption

Windows merges every pointing device into one cursor. For gun play the plugin un-merges them with a Raw Input router (`WM_INPUT` with `RIDEV_INPUTSINK` on the game window) that correlates each event's source device to a player. It runs whenever a gun is in play — **including single player**, where it pins aim to the selected gun so a desk mouse or spare gun can't steer. Mouse-only 1P skips it and keeps the classic merged cursor.

Correlation ladder, most to least confident:

1. **Exact raw device path** — Sinden entries carry theirs from detection.
2. **Shared physical USB parent** — ties a COM gun's port to its sibling HID mouse interface; this is what tells two *identical* guns apart.
3. **VID/PID** — unique guns.
4. **VID/PID in stable path order** — the identical-PID last resort; the range's **Swap P1 ↔ P2** button fixes a wrong guess.

Then the special cases, which are *normal*, not errors:

- **Unmatched relative mice** drive the **Desktop mouse (aim only)** player, if one is configured. A desk mouse never steers a gun seat.
- **Device-less absolute streams** (`SendInput` injection — a vendor app moving the cursor for its gun) are adopted by the first gun player whose own device hasn't produced aim yet.
- **Unmatched real absolute devices** are adopted **only** by a player whose gun aims through a virtual driver mouse (GunCon 3) — a spare gun on the desk must never steer a player it wasn't assigned to.

Adoption shows up in the range footer as `(adopted unmatched aim source)` and in the log as `Raw input: adopted virtual-driver mouse ... for P1`. For a GunCon 3 that line is the system working exactly as designed.

Keyboards correlate the same way, which is how gun buttons that present as *keyboard keys* (GUN4IR, Sinden) reload only their own player; an uncorrelated desk keyboard reloads P1. Key auto-repeat is filtered, and raw input has no double-click synthesis, so rapid trigger work arrives as clean per-press events.

One engine-specific wrinkle: raw input registration is per-process, and the editor's high-precision mouse mode replaces it during PIE captures. The router re-asserts its registration on window activation and every 250 ms — you'll see `Raw input registration was replaced elsewhere; re-asserting` in the log when that fight happens. Details in [[Troubleshooting]].

## The range session

**Start Range Session** is what the picker's confirm buttons actually do: enter game control for every active seat, update the Sinden border, and start (or stop) the raw router to match the session — running for 2P and for 1P-with-a-gun, absent for mouse-only 1P. It does **not** open the range; `bShowRangeOnConfirm` decides that separately. While the session runs, the router's per-device streams also mirror onto the subsystem's Blueprint events (**On Gun Aim** / **On Gun Trigger Pulled** / **On Gun Reload Requested** — [[guide 6|Blueprint-06-Two-Players]]).

> **Version note:** **Start Range Session** and the three input events are Blueprint-exposed on `main` since commit `42ffe9d` (they ship with the next release). On the v1.0.2 binaries they're C++-only — there, keep the stock picker in the loop for confirm. See [[guide 5|Blueprint-05-Host-Game-Confirm]].

## Hot-plug and the disconnect contract

An always-on USB topology watcher fires on every Windows device change; the subsystem debounces the burst (0.75 s of quiet) and rescans. After every rescan — hot or manual —

- Every seat is **re-seated on its same physical gun** by identity (USB composite parent, then COM port, then raw mouse path, then VID/PID), because detection indices shift.
- A gun **replugged on the same port** whose serial backend went stale gets its link reopened and game control re-entered automatically (`P1 backend unhealthy after replug - reopening COM5`).
- The picker's lists rebuild in place with your picks preserved.

The broadcasts, in event order:

| Event | Payload | When |
|---|---|---|
| **On Gun Disconnected** | `Gun`, `Player Index` | A physical gun vanished. `Player Index` is the seat it held, or `-1` if unassigned. **The seat is already freed and its backend torn down when this fires** — safe to immediately re-show gun config. |
| **On Gun Connected** | `Gun` | A gun arrived (fires per gun, after the debounced rescan). |
| **On Detected Guns Changed** | — | The list changed for any reason; UI listing guns should repopulate. |
| **On Status Changed** | — | Anything about selection/status changed; cheap catch-all for status lines. |

A host game binds **On Gun Disconnected** to pause and re-raise its gun configuration — the flagship walkthrough is [[guide 4|Blueprint-04-Pause-on-Disconnect]]. If *no* gun was selected at all and the startup panel is enabled, the first arrival re-opens the picker on its own.

## Panels and layers

All UI is C++-built (zero content), added to the viewport at fixed z-orders: range 9000, picker/options 9500, and the Sinden border at 9900 — topmost, because the tracking frame must never sit under a panel scrim. The range insets its own UI into a **border safe zone** while the border is visible, so nothing sits under the frame. Reskinning options (and their limits) are [[guide 8|Blueprint-08-Reskinning-Panels]].
