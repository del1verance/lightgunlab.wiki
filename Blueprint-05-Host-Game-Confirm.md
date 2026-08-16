*Blueprint guide 5 of 9 · previous: [[Pause on gun disconnect|Blueprint-04-Pause-on-Disconnect]] · next: [[Two players|Blueprint-06-Two-Players]]*

By default the plugin behaves like its own test bed: confirming the picker opens the aim test range, and the range is the home screen. A host game wants the opposite — picker as a setup step, then straight back to *your* menus. One setting flips it.

## 1. Flip the flag

`Config/DefaultGame.ini` of your project:

```ini
[/Script/LightgunLab.LightgunSettings]
bShowRangeOnConfirm=False
```

(Also editable in the editor under **Project Settings → Game → Lightgun Lab**.)

## 2. What confirm still does — and why you still want it

With the range suppressed, the picker's confirm is not a no-op — it's the moment the session becomes real. Confirm still:

1. Applies the pick(s) — **Select Gun For Player** / **Select Mouse For Player** with your dropdown choices, persisted for next launch.
2. Calls `StartRangeSession()`: enters game control for every active seat (the gun's own trigger recoil goes silent; the game owns the solenoid) and **starts the per-device raw aim routing** — the thing that pins aim to the selected gun no matter how many mice are attached.
3. Closes the panel and hands focus back to your game.

The two-player confirm button even relabels itself to match the posture: **Start two-player range** when the range will open, **Confirm two players** when it won't.

> **Building your own picker instead?** Step 2 used to be the blocker: `StartRangeSession()` was C++-only in v1.0.2. It's now BlueprintCallable (on `main` since commit `42ffe9d`; ships with the next release) — call **Start Range Session** after applying your selections and your own UI fully replaces the stock confirm. On v1.0.2 binaries, keep the stock picker in the loop (reskinning notes: [[guide 8|Blueprint-08-Reskinning-Panels]]).

## 3. The surrounding flow

**Boot.** Leave `bShowStartupPanel=True` and the picker raises itself once the first world is up — before your title screen logic if you like, or set it `False` and summon it yourself at the right moment with **Show Startup Panel**.

**From the pause menu.** Two nodes, two buttons:

- *"Gun setup"* → drag off `Lightgun` → **Show Startup Panel**. Same panel, same live lists, same tests; on confirm it re-seats, re-seizes, restarts routing, and closes. Combine with **Set Game Paused** around it.
- *"Test range"* → **Show Calibration Screen**. The full aim range as a diagnostic, reachable any time. Its **Back to gun select** button leads to the picker — whose confirm (range flag now false) drops back to your game.
- There's also **Show Options Panel** — gun switch, recoil mode/strength, border, outputs toggles — the player-facing options card.

```mermaid
flowchart LR
    A["your game"] -->|pause menu: Gun setup| B["Show Startup Panel"]
    A -->|pause menu: Test range| C["Show Calibration Screen"]
    B -->|confirm = seats + control + routing| A
    C -->|Back to gun select| B
```

## 4. Sanity checklist for the host posture

- `bShowRangeOnConfirm=False` — confirm returns to you.
- Picker (stock) stays in the flow — it's what starts aim routing.
- Bind **On Gun Disconnected** → pause + **Show Startup Panel** ([[guide 4|Blueprint-04-Pause-on-Disconnect]]).
- Run borderless fullscreen; if Sindens are in play the border overlays *your* game, so inset critical HUD by the border thickness while **Is Border Visible** is true ([[Sinden]] has the numbers).
