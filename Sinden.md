The Sinden Lightgun aims by watching a white border the game draws and is driven through its own desktop software — the plugin talks to that software's TCP recoil server rather than to the gun directly. **Fully bench-validated** (V2.08b software, single- and two-player), and the gun with the most sharp edges; every pitfall below was hit on real hardware so you don't have to.

**Status: community-validated.** ✔ aim ✔ recoil ✔ empty-chamber clunk ✔ vibration tap ✔ two guns, both seat orders

## Detection

| What | Value |
|---|---|
| USB identity | HID mouse, VID `16C0`, PID `0F01` (P1 model) / `0F02` (P2 model) / `0F38` (P1) / `0F39` (P2) |
| Control channel | TCP to the Sinden software's recoil server, default `127.0.0.1:13000` — the gun's `ComPort` field stays empty |
| Picker line | `Sinden Lightgun` — or with two guns, `Sinden Lightgun A (PID 0F01)` / `Sinden Lightgun B (PID 0F02)` |
| Extra | Every *physical* gun is enumerated separately (via the raw input device list), and its raw device path is captured so two-player routing can match it exactly — even for identical PIDs |

Detection also checks that the Sinden software process (`Lightgun.exe`) is running. If it isn't, the picker warns: `Sinden software is NOT running - start it (aiming and recoil both need it).`

## Setup

1. Install the **Sinden software, V2.08a or newer**, and calibrate your gun in it as usual. The software must be running whenever you play — it does the camera tracking that moves the cursor.
2. **Start the recoil server** — on the software's *recoil outputs* tab, either tick its autostart checkbox or click **Start Recoil Server** manually after the software is up.
3. **Never launch the software with the `tcpserver` command-line argument.** Bench-confirmed on V2.08b: that launch path races the gun connection at boot — the server binds and accepts TCP, but its dispatcher holds a dead gun reference and **silently ignores every command**. In-app trigger recoil and the tab's test box still work, which makes it maddening to diagnose. If TCP recoil is silent while trigger-pull recoil works: stop and restart the recoil server on that tab.
4. Run the game **borderless fullscreen**. The tracking border must reach the physical screen edges; a windowed or exclusive-fullscreen game breaks aim.

If your software uses a non-default port, mirror it in the plugin: `SindenTcpPort` must match `SindenTcpPort` in `Lightgun.exe.config` (V2.08b default 13000). Non-local setups can point `SindenHost` elsewhere.

## The border

The plugin draws Sinden's native-game guidance: a **white frame at 2% of screen height inside a 3% black frame**, on top of everything (the tracking frame must never sit under a panel scrim). It appears the moment a Sinden is *detected* — you need it to aim at the picker itself — then follows your picks: up while any selected gun is a Sinden, gone when none is. The plugin's own range insets its UI into a **border safe zone** so nothing sits under the frame; host games drawing their own HUD should do the same (inset by `(BorderWhitePercent + BorderBlackPercent)%` of viewport height on all edges while **Is Border Visible** is true).

Knobs: `bBorderAutoShow`, `BorderWhitePercent` (0.5–8), `BorderBlackPercent` (0–10), plus **Set Border Visible** / **Set Border Percents** at runtime and sliders in the options panel.

## Capabilities and feel

| Event | What the gun does | Command |
|---|---|---|
| Live round | Solenoid kick | `A` (strength set via `N0`–`N10`, default 8) |
| Empty magazine | Soft empty-chamber clunk | `U4` by default (`SindenEmptyChamberStrength` 0–10; Sinden's docs suggest 4–5) |
| Reload / damage / vibration | Its lightest *feelable* solenoid tap — the Sinden has no rumble motor | `U3` by default (`SindenVibrationStrength` 1–10) |
| Gun effects | Raw passthrough, e.g. the `T2200` shotgun rack | via **Play Gun Effect** |

The vibration default is 3 for a bench-measured reason: **`U1` and `U2` sit below the solenoid's physical actuation threshold** on real hardware — the command succeeds, nothing moves. If "vibration" feels like nothing, raise `SindenVibrationStrength`; it stays clearly lighter than a kick (`A`) or the dry-fire clunk.

## How the plugin drives it (the laws)

- **One TCP connection, ever.** The recoil server treats each received chunk as one command, and a second connection — or reconnect churn — wedges it until the software restarts. The plugin holds one process-wide, paced connection for the whole session; reselects, swaps, and mode switches never close the socket. Both guns share it.
- **Recoil is enabled on takeover.** Fresh software instances boot with recoil *disabled*: every `A` is silently ignored until a `J1` arrives (bench-confirmed). The plugin sends `J1`, then `K0` (game commands only — suppresses the gun's own trigger recoil), then `N<strength>` on entering game control, and `K1` on release.
- **Commands are paced ≥ 200 ms apart** (`SindenCommandGapMs`, clamp 15–1000). Faster spacing coalesces messages, which the server rejects — and on the bench appeared to kill its reader mid-session. Lower at your own risk.
- **Rapid fire collapses into bursts.** Queued runs of single fires for the same player become one `T<count>120` burst (up to 9 shots, 120 ms apart) that the gun paces internally — so pacing never costs you shots. Runs never collapse across players.
- **No mode switches near fires.** Single-shot is the server's default mode; a `D` mode-switch shortly before a fire was observed to eat that fire on the bench, so the plugin never sends one.

## Two Sindens

The software assigns each physical gun a seat — Lightgun **A** and **B** — and the TCP protocol addresses them by `1`/`2` command prefix. In two-player mode the plugin's prefix follows the *hardware's* A/B identity (from the PID), not your seat assignment, because the software addresses physical guns. Two same-model guns (both P1-model PIDs) get an A/B guess by stable order. Either way, if the wrong gun kicks: shoot **Swap P1 ↔ P2** on the range — it swaps assignments wholesale without touching the connection. The picker says exactly this in its two-player note.

Aim arrives as genuine per-device raw input (bench-confirmed; the injected-stream fallback stayed idle), so two Sindens track independently even before any of this matters.

## Healthy looks like

- Picker/options status: `Sinden A via 127.0.0.1:13000` — and unhealthy: the same line plus `(recoil server not connected - start Sinden software / 'Start Recoil Server')`.
- Range footer: `Aim locked to: Sinden Lightgun` over a correlation line like `P1: 1 mouse / 1 kbd`.
- Log: `Connected to Sinden recoil server 127.0.0.1:13000`. The warning form is `Sinden recoil server not reachable yet: ...` — harmless at startup (the connection is lazy and self-heals with a 3 s retry), a diagnosis if it persists.

Recoil silent anyway? The complete symptom table is in [[Troubleshooting]] — the top three Sinden causes are the `tcpserver` launch arg, the recoil server simply not started, and a wedged server from an earlier double-connection (restart the software once).
