## Which engine versions are supported?

Unreal Engine **5.8** on **Windows 64-bit** — developed and validated against 5.8.1, with prebuilt editor binaries in each release matching that version. The module's platform allow-list is Win64: the plugin compiles out of non-Windows targets rather than breaking them, but there is no gun support off Windows (detection is SetupAPI, routing is Raw Input — both Win32). Older engine majors are untested and unsupported; the UI is built on plain UMG/Slate, so porting backward is mostly a build exercise, on you.

## Will it be on Fab?

The repo already carries the Fab packaging pipeline (`Scripts/Make-FabZip.ps1` builds the source-only submission zip), so: in progress. Until it lands, [GitHub releases](https://github.com/del1verance/lightgunlab/releases) are the distribution — same plugin, MIT licensed either way.

## My gun isn't recognized — how do I add it?

If it's a serial gun speaking one of the known dialects but with USB IDs the table doesn't know (new firmware revisions do this — the bench GUN4IR itself enumerated as an undocumented PID), map it yourself with an **ID override**. The picker line for an unknown device shows its VID/PID: `Unknown serial device (COM7, VID 2341 PID 8049)`.

**Editor**: Project Settings → Game → **Lightgun Lab** → Detection → **Id Overrides** → add an entry: your `Vid`, `Pid`, and the `Model` whose protocol the gun speaks.

**Ini** (`Config/DefaultGame.ini`; values in decimal — 9025/32841 here = 0x2341/0x8049):

```ini
[/Script/LightgunLab.LightgunSettings]
+IdOverrides=(Vid=9025,Pid=32841,Model=Gun4IR)
```

Overrides are checked before the built-in table, and the gun then behaves as a full member of that model — recoil, control seizure, everything. If it works, [report the IDs](https://github.com/del1verance/lightgunlab/issues) so the built-in table learns them.

A gun speaking a genuinely *unknown protocol* can't be mapped this way — the picker still offers it aim-only, and the plugin never writes to hardware it doesn't understand. Same issue tracker; bring vendor docs.

## Two players — one PC or two?

**Two guns, one PC** is the built-in mode: one game instance, per-device raw-input routing, two seats ([[guide 6|Blueprint-06-Two-Players]]). Multi-PC play is just your game's ordinary networking with each machine running its own subsystem and its own gun — nothing lightgun-specific to configure, and each PC's `PlayerSlot` setting can label its seat for [[outputs|Outputs-Mode]] rigs.

## Does my AimTrak / other MAMEHooker-era gun work?

Not directly — but through [[Outputs mode|Outputs-Mode]] the game emits the MAME output protocol those rigs already consume, so anything MAMEHooker/QMamehook/Hook of the Reaper can drive (AimTrak recoil, custom cab solenoids, lamps) works with its existing config. Aim-wise such guns are mice, so single player works out of the box; per-device 2P routing depends on the device exposing a stable identity, which is untested territory — reports welcome.

## Can I skip the plugin's picker entirely?

Yes. Selection, control, feedback, and events are all Blueprint-callable, and since commit `42ffe9d` on `main` (shipping with the next release) so are the last two pieces: the confirm finale **Start Range Session** (game control for all seats + per-device aim routing) and the per-player input streams (**On Gun Aim** / **On Gun Trigger Pulled** / **On Gun Reload Requested**, plus polled **Get Aim For Player**). Your own UI can fully replace the stock picker — recipe in [[guide 8|Blueprint-08-Reskinning-Panels]], input wiring in [[guide 6|Blueprint-06-Two-Players]]. On the v1.0.2 binaries those two pieces are still C++-only; keep the stock picker in the loop there.

## Where do settings and logs live?

Settings: project defaults in `Config/DefaultGame.ini` under `[/Script/LightgunLab.LightgunSettings]`; runtime changes persist to the user config layer. Full key reference: [[guide 9|Blueprint-09-Settings]]. Logs per build type: top of [[Troubleshooting]].

## License?

**MIT** — plugin, test bed, demo, hooker configs, all of it. Commercial use, closed-source games, forks: yes. Attribution per the license text; protocol credits for the vendor documentation the backends were built from are in the repo README.
