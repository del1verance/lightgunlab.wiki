The demo is the plugin's aim test range as a standalone Windows app. No Unreal, no build step: unzip, run, shoot.

## Get it running

1. Download **`LightgunLab-Demo-<version>-Win64.zip`** from the [latest release](https://github.com/del1verance/lightgunlab/releases/latest).
2. Unzip anywhere and run **`LightgunLab.exe`**.
3. Plug in your gun(s) — before or after launch, both work. Hot-plug is live: a gun plugged in while the picker is open appears in its list in place.

Gun-specific prerequisites (Sinden software, GunCon 3 driver, RS3 PSU) are on each gun's page — see the matrix on [[Home]].

## What you'll see

**First: the picker** — a panel titled **LIGHTGUN SETUP** listing every detected device, with **One player ‖ Two players** modes (it opens straight into two-player when two real guns are detected, each seat pre-filled from the gun's own P1/P2 identity). Per seat you get **Test recoil** and **Test vibration** buttons — they grey out where the hardware lacks the feature (a GunCon 3 or the desktop mouse disables both). **Rescan** re-runs detection, though hot-plug usually beats you to it.

**Then: the range.** Confirming drops you into the **AIM TEST RANGE** with a live 6-round weapon per player:

- A crosshair tracks your gun (the OS cursor is fully hidden). P1 is blue, P2 red.
- On-screen shots spend a round and fire recoil, with an expanding hit ring and ammo pips.
- On an empty magazine the trigger just clicks — **no recoil**. That's the ammo gate, and it's the whole point.
- Reload: shoot offscreen, press any non-trigger gun button, or hit any keyboard key. In two-player, each gun reloads only itself; the desk keyboard reloads P1.
- The on-screen buttons (**Back to gun select**, **Crosshair: ON/OFF**, **Swap P1 <-> P2**) are pressed by *shooting* them — costs no ammo, rings in the shooter's color.
- The footer names the device your aim is locked to, straight from the input router — e.g. `Aim locked to: GUN4IR (P1, COM5)`. If a gun kicks for the wrong player in 2P, shoot **Swap**.

## Run it borderless fullscreen

The demo (like any lightgun game) belongs in **borderless fullscreen**. For Sinden owners this is a hard requirement — the white tracking border must reach the physical screen edges — and for everyone else it keeps cursor aim exactly 1:1 with the display.

## Where the log lives

The demo is a Shipping build, but logging is deliberately kept on — its whole purpose is hardware test reports. The full detection and routing story lands at:

```
%LOCALAPPDATA%\LightgunLab\Saved\Logs\LightgunLab.log
```

Every scan, selection, per-device correlation, hot-plug event, and Sinden connection attempt is in there.

## Filing a hardware report

The serial guns beyond GUN4IR (OpenFIRE, Blamcon, RS3 Reaper) and GunCon 3 are built verbatim from vendor documentation and waiting on community confirmation. If you own one, a ten-minute session in the demo plus an [issue](https://github.com/del1verance/lightgunlab/issues) is genuinely valuable. A good report contains:

1. **The log file** (path above). This is the important part — attach it, don't excerpt it.
2. Your gun model and firmware version, plus how the picker listed it (the exact dropdown line — it includes the COM port and, for unknown IDs, the VID/PID).
3. What you tried and what happened, feature by feature: aim tracking, trigger, recoil on live rounds, silence on empty, vibration/reload buzz, non-trigger-button reload, offscreen reload — and for two guns, whether each kicked only for its own player.
4. Your Windows version and whether the demo ran borderless fullscreen.

"Everything worked" is a great report too — it promotes a gun from *built to spec* to *community-validated*.
