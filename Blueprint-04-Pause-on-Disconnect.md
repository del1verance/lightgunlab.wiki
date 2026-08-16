*Blueprint guide 4 of 9 · previous: [[A complete gun|Blueprint-03-Complete-Gun]] · next: [[Host-game confirm flow|Blueprint-05-Host-Game-Confirm]]*

A player trips over the USB cable mid-boss. The wrong answer is a crosshair frozen in the corner while they die. The right answer: the game pauses itself and raises the gun config, and when the gun comes back, play resumes. Hot-plug support gives you the events; this guide wires them.

## What the plugin already did before your event fires

When a gun vanishes, the subsystem rescans (debounced ~0.75 s), and **by the time On Gun Disconnected reaches you the seat is already freed and its backend torn down** — released, closed, safe. You will not double-free anything; your handler is pure game-flow.

The payload: `Gun` (a `Detected Lightgun` struct — the departed gun's identity) and `Player Index` — the seat it held, or **-1 if it wasn't assigned to anyone** (a spare on the desk; usually ignorable).

## The flagship recipe: pause and re-raise the picker

In a persistent Blueprint (Game Instance, or a controller that lives across the match):

1. After storing `Lightgun` ([[guide 1|Blueprint-01-Getting-the-Subsystem]]), drag off it → **Bind Event to On Gun Disconnected** → wire a **Custom Event** named `HandleGunDisconnected`. It gains the pins `Gun` and `Player Index`.
2. From `HandleGunDisconnected`:
   - **Branch** on `Player Index >= 0` — only react to guns that held a seat.
   - **True** → **Set Game Paused** (`Paused` = true) → drag off `Lightgun` → **Show Startup Panel**.
3. Optionally **Break DetectedLightgun** on `Gun` and put `Display Name` in your pause message — *"GUN4IR (P1, COM5) disconnected"* beats *"controller lost"*.

The stock picker handles the rest of the interaction: its lists live-update on rescans, the returning gun reappears in place, and the player re-confirms. On confirm the panel re-seats, re-seizes control, restarts aim routing — and closes.

4. To unpause when they confirm: bind **On Status Changed** (it fires on every selection change) to a `CheckResume` custom event → **Branch** on **Is Game Paused** AND **Has Active Gun** → **True** → **Set Game Paused** (`Paused` = false). Guarded like that, it's cheap and can't misfire.

```mermaid
flowchart TD
    A["On Gun Disconnected (Gun, Player Index)"] --> B{"Player Index >= 0?"}
    B -->|no| Z["ignore - spare gun"]
    B -->|yes| C["Set Game Paused: true"] --> D["Show Startup Panel"]
    E["player replugs / picks again, confirms"] --> F["On Status Changed"] --> G{"paused AND Has Active Gun?"}
    G -->|yes| H["Set Game Paused: false"]
```

## The companion: auto-reseat on reconnect

If you'd rather skip the picker for a plain replug of the *same* gun:

1. In `HandleGunDisconnected`, save `Player Index` and (from **Break DetectedLightgun**) `Display Name` into variables, e.g. `LostSeat`, `LostGunName`.
2. Drag off `Lightgun` → **Bind Event to On Gun Connected** → custom event `HandleGunConnected` (pin `Gun`).
3. In it: **Break DetectedLightgun** → **Branch** on `Display Name == LostGunName`.
4. **True** → find the arrival's index: **Get Detected Guns** → **For Each Loop** → break each element, compare `Display Name` — on match, feed `Array Index` into **Select Gun For Player** (`Player Index` = `LostSeat`, `Index` = the found index) → **Set Game Paused** (false) → clear `LostSeat`/`LostGunName`.

A replug is a fresh detection, so re-selecting by *name* is the honest way to say "same physical gun" from Blueprint. (Same-name twins — two identical guns — include their A/B or PID tag in `Display Name`, so this still lands on the right one.)

## Notes

- **Where to bind**: somewhere that outlives level changes — Game Instance Blueprint is ideal. Bind once; do not re-bind every BeginPlay of a respawning actor.
- **The free fallback**: if *no* gun is selected at all (fresh boot, nobody confirmed), a first arrival re-opens the picker automatically — provided the startup panel is enabled. Hosts that set `bShowStartupPanel=False` own the whole flow through these events instead.
- **Unassigned departures** (`Player Index` = -1) also fire the event — that's deliberate, so gun-listing UI can refresh. Pair with **On Detected Guns Changed** if you show a live device list.
- The demo's `%LOCALAPPDATA%\LightgunLab\Saved\Logs\LightgunLab.log` shows the whole dance: `P1 gun disconnected: ...`, `Gun connected: ...`, re-seat lines. Useful while building this.
