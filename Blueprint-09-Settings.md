*Blueprint guide 9 of 9 · previous: [[Reskinning the panels|Blueprint-08-Reskinning-Panels]]*

Every tunable lives on one `ULightgunSettings` object (a Developer Settings class): editable in **Project Settings → Game → Lightgun Lab**, settable in ini, readable from Blueprint, with runtime setters on the subsystem for the player-facing knobs.

## Reading settings in Blueprint

Settings properties are `BlueprintReadOnly`. Read them with the engine's class-defaults node:

1. Place **Get Class Defaults**.
2. Set its `Class` pin to **Lightgun Settings**.
3. Output pins appear for every Blueprint-visible property — check the ones you need in the node's *pin visibility* (the eye icon / details panel). Pin names are the auto-spaced forms of the C++ names below (`bShowRangeOnConfirm` → `Show Range On Confirm`, `CrosshairColorP1` → the crosshair color, etc.).

Typical uses: reading `CrosshairColorP1` / `CrosshairColorP2` so your HUD matches the range's seat colors; reading `Show Range On Confirm` to branch menu flow; reading border percents to compute a HUD safe-zone inset.

## Writing settings at runtime

Blueprint writes go through the subsystem — each setter applies live *and* persists via `SaveConfig`:

| Node | What it does |
|---|---|
| **Set Recoil Mode** | Direct / Outputs / Disabled; leaving Direct releases game control ([[Core Concepts|Core-Concepts]]) |
| **Set Recoil Strength** | 0–10; pushed live to an in-control Sinden as `N<strength>` |
| **Set Outputs Enabled** (`b Tcp`, `b Window Messages`) | Starts/stops the outputs servers on the spot |
| **Set Border Visible** / **Set Border Percents** | Border on/off; white/black thickness (clamped 0.5–8 / 0–10) |
| **Save Settings** | Persists the whole current state — gun choice, mode, strengths, border. The options panel's *Close* calls exactly this |

Gun selection nodes (**Select Gun For Player** etc.) persist their own choices as they go — the picker remembers without help.

**Where writes land:** runtime saves go to the *user* config layer (`Saved/Config/…/Game.ini` next to the project in editor builds; under `%LOCALAPPDATA%\<YourProject>\Saved\Config\Windows\` in packaged builds). Deleting that file resets a machine to your project defaults.

## The full ini reference

Project defaults go in `Config/DefaultGame.ini` under this exact section header:

```ini
[/Script/LightgunLab.LightgunSettings]
```

### General

| Key | Default | Range | Meaning |
|---|---|---|---|
| `bAutoDetectOnStartup` | `True` | | Scan USB and restore the saved selection at subsystem init |
| `bShowStartupPanel` | `True` | | Raise the picker once the first map is up; also gates the "first gun arrival re-opens the picker" hot-plug behavior |
| `bShowRangeOnConfirm` | `True` | | Open the aim test range on picker confirm. Host games set `False` ([[guide 5|Blueprint-05-Host-Game-Confirm]]) |
| `RecoilMode` | `DirectSerial` | `DirectSerial` `OutputsOnly` `Disabled` | The recoil channel ([[Core Concepts|Core-Concepts]]) |
| `PlayerSlot` | `1` | 1–4 | 1P seat number: picks the Sinden command prefix (clamped to A/B = 1–2 there) and the `P{n}_` outputs prefix |
| `RecoilStrength` | `8` | 0–10 | Applied where the gun supports strength (Sinden `N`) |
| `PreferredModel` / `PreferredComPort` | `None` / empty | | Persisted P1 pick (written by selection; not meant for hand-editing) |

### Two Player

| Key | Default | Range | Meaning |
|---|---|---|---|
| `bTwoPlayerMode` | `False` | | Last mode chosen on the picker |
| `bAllowMouseAsGun` | `True` | | Offer "Desktop mouse (aim only)" as a 2P pick |
| `CrosshairColorP1` | `(R=0.25,G=0.55,B=1.0)` | linear color | P1 crosshair (arcade blue) |
| `CrosshairColorP2` | `(R=1.0,G=0.3,B=0.25)` | linear color | P2 crosshair (arcade red) |
| `PreferredModelP2` / `PreferredComPortP2` / `bPreferredP2IsMouse` | `None` / empty / `True` | | Persisted P2 pick |

### Sinden

| Key | Default | Range | Meaning |
|---|---|---|---|
| `SindenHost` | `127.0.0.1` | | Recoil server host |
| `SindenTcpPort` | `13000` | | Must match `SindenTcpPort` in `Lightgun.exe.config` |
| `SindenEmptyChamberStrength` | `4` | 0–10 | Dry-fire clunk (`U`); Sinden's docs suggest 4–5 |
| `SindenVibrationStrength` | `3` | 1–10 | Vibration-tap stand-in; 1–2 are physically imperceptible ([[Sinden]]) |
| `SindenCommandGapMs` | `200` | 15–1000 | Pacing between TCP commands; 200 is bench-safe, lower at your own risk |
| `bBorderAutoShow` | `True` | | Border auto-shows while a Sinden is detected/selected |
| `BorderWhitePercent` | `2.0` | 0.5–8 | White frame, % of screen height |
| `BorderBlackPercent` | `3.0` | 0–10 | Black frame outside it |

### Outputs

| Key | Default | Meaning |
|---|---|---|
| `bEnableTcpOutputs` | `False` | MAME network-protocol TCP server ([[Outputs mode|Outputs-Mode]]) |
| `bEnableWindowMessageOutputs` | `False` | Classic `MAMEOutput` window messages for MAMEHooker 5.1 |
| `OutputsTcpPort` | `8000` | TCP server port (binds localhost only) |
| `OutputsGameName` | `lightgunlab` | Sent as `mame_start = <name>`; hooker apps match their `<name>.ini` against it |
| `RecoilOutputName` | `CtmRecoil` | The recoil pulse's output name → `P1_CtmRecoil` (DemulShooter-style ini convention) |

### Per-Gun and Detection

| Key | Default | Meaning |
|---|---|---|
| `RS3FireCommand` | `Z5` | RS3 fire command `Z1`–`Z5` (progressive side-LED states) |
| `bOpenFireAmmoDisplay` | `True` | Send live ammo to OpenFIRE's OLED (`FDA<n>`) |
| `IdOverrides` | empty | Extra `VID/PID → model` mappings, checked before the built-in table — see the [[FAQ]] for the recipe |

An `IdOverrides` entry in ini (values in decimal — `9025`/`32838` = `0x2341`/`0x8046`):

```ini
+IdOverrides=(Vid=9025,Pid=32838,Model=Gun4IR)
```

(The Project Settings editor is friendlier for these — it takes hex-free input and writes the ini for you.)
