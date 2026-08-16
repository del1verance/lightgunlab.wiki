From empty project to a gun that kicks on live rounds, in about ten minutes.

## Requirements

- Unreal Engine **5.8** (the plugin is developed and validated against 5.8.1), Windows 64-bit. The module's `PlatformAllowList` is Win64 — it compiles out everywhere else.
- Your game should run **borderless fullscreen** (required for the Sinden border overlay; correct for cursor aim everywhere).
- Gun-side prerequisites are per gun (Sinden software, GunCon 3 driver) — see each gun's page.

## 1. Install the plugin

Copy `Plugins/LightgunLab` from the repo (or unzip the plugin zip from a [release](https://github.com/del1verance/lightgunlab/releases/latest)) into your project:

```
<YourProject>/Plugins/LightgunLab
```

Enable it (Edit → Plugins → Input → **Lightgun Lab**) and build. Release zips include prebuilt Win64 editor binaries for UE 5.8.1, so a Blueprint-only project can use it without a compiler as long as the engine version matches; any C++ project just builds it from source like any other plugin.

There are no content dependencies — every panel and widget is constructed in C++ at runtime, so nothing needs migrating and nothing can go missing.

## 2. First run

Press Play. With defaults, the plugin:

1. Initializes `ULightgunSubsystem` (a Game Instance Subsystem — it exists from startup, no spawning).
2. Scans USB for guns (`bAutoDetectOnStartup`) and restores your last-used selection.
3. Shows the **LIGHTGUN SETUP** picker once the first game world is up (`bShowStartupPanel`).
4. On confirm: seizes game control of the selected gun(s), starts per-device raw aim routing, and — with `bShowRangeOnConfirm` at its default — opens the aim test range.

That last flag is the fork in the road.

## 3. Pick your integration posture

**Test-bed posture (the default).** The range is the home screen: confirm opens it, its only exit is back to the picker. This is what the plugin's own test project wants, and it's the fastest way to verify hardware while you build.

**Host-game posture.** Your game has its own screens; you want the picker as a setup step that hands control back. Set this in your `Config/DefaultGame.ini`:

```ini
[/Script/LightgunLab.LightgunSettings]
bShowRangeOnConfirm=False
```

Confirm then closes the picker and returns to your game — game-control seizure and raw aim routing still happen (that part is the point of confirming) — and the range stays reachable as a diagnostic via **Show Calibration Screen**. The full flow, including reopening the picker from a pause menu, is [[Blueprint guide 5|Blueprint-05-Host-Game-Confirm]].

## 4. Minimum viable integration

The plugin ships the weapon core: `ULightgunWeapon`, a magazine plus the ammo gate. Wire your trigger to it and you're done — it fires recoil on live rounds, dry-fires silently on empty, and feeds ammo counts to outputs and the OpenFIRE OLED:

1. **Get LightgunSubsystem** → promote to a variable ([[guide 1|Blueprint-01-Getting-the-Subsystem]]).
2. **Construct Object from Class** → **Lightgun Weapon**, call **Initialize**, keep a reference ([[guide 3|Blueprint-03-Complete-Gun]]).
3. Trigger input → **Try Fire**. Reload input → **Reload**. Bind **On Ammo Changed** / **On Dry Fire** / **On Reloaded** to your HUD.
4. Bind **On Gun Disconnected** → pause and re-show the picker ([[guide 4|Blueprint-04-Pause-on-Disconnect]]).

If your game already has a weapon system, skip the weapon object and call the subsystem directly — **Fire Recoil** when a live round fires, **Notify Empty** on a dry pull, **Set Ammo** when the count changes ([[guide 2|Blueprint-02-First-Recoil]]). The one rule either way: your code decides live vs empty, and only live rounds fire recoil. That contract is [[Core Concepts|Core-Concepts]].

In C++, the same surface:

```cpp
ULightgunSubsystem* LG = GetGameInstance()->GetSubsystem<ULightgunSubsystem>();
LG->FireRecoil();     // live round -> solenoid kick
LG->NotifyEmpty();    // dry fire   -> silence (RS3: Z0 state, Sinden: soft clunk)
LG->SetAmmo(Count);   // feeds P1_Ammo output + OpenFIRE's OLED
LG->NotifyDamaged();  // rumble pulse + P1_Damaged output
```

## 5. Ship it

Players with cabinet rigs flip recoil mode to **Outputs** in the Lightgun Options panel and the game emits MAME-compatible outputs instead of (or alongside) direct control — nothing extra to build; see [[Outputs Mode|Outputs-Mode]]. Every tunable (strengths, pacing, border, colors, ID overrides) is a `ULightgunSettings` config key — the full ini reference is in [[guide 9|Blueprint-09-Settings]].
