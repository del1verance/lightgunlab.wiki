*Blueprint guide 2 of 9 · previous: [[Getting the subsystem|Blueprint-01-Getting-the-Subsystem]] · next: [[A complete gun|Blueprint-03-Complete-Gun]]*

Goal: pull the trigger, feel the kick — and learn the one contract the whole plugin is built around.

## Prerequisites

- A gun selected and confirmed in the picker (run the game once and confirm; the choice persists).
- Recoil mode **Direct** (the default — check the Lightgun Options panel if unsure).
- Gun-side setup done (for a Sinden: software running, recoil server started — see [[Sinden]]).

## Steps

1. Store the subsystem as `Lightgun` ([[guide 1|Blueprint-01-Getting-the-Subsystem]]).
2. Add your fire input event — an Enhanced Input action's `Triggered` exec, or a plain **Left Mouse Button** → `Pressed` event. (A lightgun's trigger *is* a left mouse click, so the ordinary click path is exactly right. The plugin's raw router never consumes input; normal input events keep flowing.)
3. Drag `Lightgun` into the graph, drag off it, and place **Fire Recoil**. Wire your input's exec into it.
4. Play (best in **Standalone** or a packaged build — see the PIE caveat in [[Troubleshooting]]). Every pull now kicks.

## The contract you just signed

**Fire Recoil means a live round left the barrel.** Nothing else. The plugin will never second-guess you — it has no idea what your magazine holds. The moment your game has ammo, the decision belongs to your weapon code:

1. Keep an integer variable `Ammo` (say, 6).
2. From your fire input, add a **Branch** on `Ammo > 0`.
3. **True** → decrement `Ammo` → **Fire Recoil** → **Set Ammo** (pass the new `Count`) → your shot logic.
4. **False** → **Notify Empty** → your click sound / RELOAD prompt. **Never Fire Recoil here.** The gun stays silent (an RS3 shows its `Z0` state, a Sinden gives its soft empty-chamber clunk) — and that silence is what makes reloading *matter*.

```mermaid
flowchart LR
    A["Fire input"] --> B{"Branch: Ammo > 0"}
    B -->|true| C["Ammo = Ammo - 1"] --> D["Fire Recoil"] --> E["Set Ammo"] --> F["shot logic"]
    B -->|false| G["Notify Empty"] --> H["click / RELOAD prompt"]
```

**Set Ammo** (pin `Count`) is the third piece: it feeds the `P1_Ammo` output for cabinet rigs and the live counter on an OpenFIRE's OLED. Call it whenever the count changes.

If this branch looks like boilerplate — it is. The plugin ships it as `ULightgunWeapon`, which is [[the next guide|Blueprint-03-Complete-Gun]].

## Notes

- **Test without wiring input**: the **Test Fire** node (and the picker's *Test recoil* button) enters game control if needed and fires one kick — handy in settings menus.
- **Nothing kicks?** Work the checklist top-down in [[Troubleshooting]] — mode, selection, and for Sinden the recoil-server pitfalls.
- **Multiplayer note**: everything here is the 1P shorthand that routes to player 0. The `...For Player` twins ([[guide 6|Blueprint-06-Two-Players]]) address a seat explicitly.
