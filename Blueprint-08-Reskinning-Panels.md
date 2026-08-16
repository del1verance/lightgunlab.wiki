*Blueprint guide 8 of 9 · previous: [[Feedback beyond recoil|Blueprint-07-Feedback-Beyond-Recoil]] · next: [[Settings from Blueprint and ini|Blueprint-09-Settings]]*

The plugin's UI — startup picker, options panel, aim test range, Sinden border — is built entirely in C++ with zero content dependencies. All four classes are `Blueprintable`. This guide is honest about what that buys you, what it doesn't, and what the *actually good* reskinning path is.

## What each widget builds (so you know what you're working with)

Each panel constructs its whole tree in `NativeOnInitialized` (the border draws in paint instead):

| Widget | Tree built at init | Behavior worth knowing |
|---|---|---|
| `ULightgunStartupPanel` | Dark scrim → centered card (min width 560) → title row with **One player ‖ Two players** toggle, status text, a one-player section (gun dropdown, *Use this gun*, *Test recoil*, *Test vibration*, *Rescan*), a two-player section (per-seat dropdowns + test buttons, confirm, rescan, note) | Binds **On Detected Guns Changed** to live-update on hot-plug; opens in 2P when two real guns are detected; test buttons grey by capability; shows the Sinden border when one is detected so you can aim at the panel itself |
| `ULightgunOptionsPanel` | Same scrim/card look → sections **GUN**, **RECOIL** (mode dropdown + strength slider), **SINDEN BORDER** (toggle + white/black % sliders), **OUTPUTS EMISSION** (two checkboxes), then *Test fire*, *Test empty click*, *Close* | *Close* persists settings via **Save Settings** |
| `ULightgunCalibrationScreen` | Transparent safe-zone padding → overlay with HUD texts and the *Back / Crosshair / Swap* buttons; crosshairs, pips, hit rings are painted, not widgets | Rebuilt fresh on every **Show Calibration Screen**; in gun sessions buttons are hit-test-invisible and pressed by shooting them |
| `ULightgunBorderWidget` | No tree — paints the black-then-white frame (percent of viewport height) in `NativePaint`; hit-test invisible | **Set Percents** is BlueprintCallable |

## The catch

`ShowStartupPanel` / `ShowOptionsPanel` / `ShowCalibrationScreen` instantiate the **native classes directly** — a Blueprint subclass is *not* picked up by them. And because each native `NativeOnInitialized` installs its own root widget, a UMG subclass's designer-tab tree is replaced at runtime: you cannot paint over the stock panels from the designer. Blueprint subclassing today is for *behavior* additions (extra logic on **Event Construct**, **On Paint** decorations, wrapping) on instances **you** create and show yourself — not for restyling what the subsystem shows.

## The good path: build your own panel on the public API

Everything the stock picker does runs through public Blueprint API — so a reskin is really a rebuild with your art, and it's not much graph. Your custom picker needs:

1. **Get Detected Guns** → populate your list (bind **On Detected Guns Changed** to repopulate on hot-plug; **Get Status Summary For Player** for status lines and warnings).
2. Selection: **Select Gun For Player** / **Select Mouse For Player** (or the 1P shorthands **Select Gun By Index** / **Select Mouse Only**), **Set Two Player Mode** for the toggle.
3. Buttons: **Test Fire For Player**, **Test Vibration For Player**, **Scan For Lightguns** for a rescan control — grey by `Recoil Capable` ([[guide 7|Blueprint-07-Feedback-Beyond-Recoil]]).
4. Border correctness: **Set Border Visible** (true) while a Sinden is listed/picked — a Sinden aims via its software regardless of selection, so it needs the border up *to point at your picker at all*.
5. Confirm's finale: **Start Range Session** — seizes control for every seat *and* starts per-device aim routing, exactly what the stock confirm does. Then close your UI.
6. Persistence: **Save Settings** when leaving.

> **Version note:** **Start Range Session** (and the per-player input events of [[guide 6|Blueprint-06-Two-Players]]) are Blueprint-exposed on `main` since commit `42ffe9d`, shipping with the next release. On v1.0.2 binaries they're C++-only — there, hand the last click to the stock picker (**Show Startup Panel** from your beautiful menu, stock panel just for confirm).

## Reskinning the range

Don't. The range is a diagnostic instrument — its value is that it's *the same everywhere*, so a hardware report from your game means the same as one from the demo. Build your own gameplay screens with [[guide 3|Blueprint-03-Complete-Gun]] weapons and leave **Show Calibration Screen** reachable from a debug menu.

## Reskinning the border

The frame's look *is* its function — Sinden's guidance is a white border (~2% of height) the camera can find, inside a black separator (~3%). Restyle within that: **Set Border Percents** (0.5–8 white / 0–10 black) and the `BorderWhitePercent` / `BorderBlackPercent` config keys. If your game draws its own frame, turn the plugin's off (**Set Border Visible** false, `bBorderAutoShow=False`) and keep yours inside the guidance — and keep your HUD out of it (inset by `(white + black)%` of viewport height while visible, which is exactly what the range's safe zone does).
