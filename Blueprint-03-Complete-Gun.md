*Blueprint guide 3 of 9 · previous: [[Fire your first recoil|Blueprint-02-First-Recoil]] · next: [[Pause on gun disconnect|Blueprint-04-Pause-on-Disconnect]]*

`ULightgunWeapon` is the arcade weapon core: a magazine plus the ammo gate, with delegates for your HUD. It owns no visuals — your actor or widget drives it and listens. This guide builds the full loop: construct, initialize, fire, dry-fire, reload, HUD.

## 1. Construct and initialize (once, at startup)

In the Blueprint that owns your weapon (Player Controller, Pawn, HUD widget…):

1. **Event BeginPlay** → place **Construct Object from Class**.
   - `Class` = **Lightgun Weapon** (the node retitles to **Construct Lightgun Weapon**).
   - `Outer` = **Self**.
2. Drag off `Return Value` → **Promote to Variable**, name it `Weapon`. (Storing it in a variable is what keeps it alive — an unreferenced UObject gets garbage-collected.)
3. Drag off `Weapon` → **Initialize**.
   - `In Subsystem` = your `Lightgun` variable ([[guide 1|Blueprint-01-Getting-the-Subsystem]]).
   - `In Player Index` = `0` (the default; use `1` for a P2 weapon — [[guide 6|Blueprint-06-Two-Players]]).

**Initialize** fills the magazine to `Magazine Size` (default 6 — a public variable, editable per instance, clamped 1–99: drag off `Weapon` → **Set Magazine Size** *before* **Initialize** if you want a different size), pushes the count to outputs/OLED via **Set Ammo**, and broadcasts **On Ammo Changed** once so your HUD starts correct.

## 2. Wire the trigger

1. Fire input event → drag off `Weapon` → **Try Fire**.
2. **Branch** on its `Return Value`:
   - **True** — a live round: ammo was spent, recoil already fired, outputs already updated. Do your game part: line trace / hit check, muzzle flash, sound.
   - **False** — dry fire: the gun already did its authentic thing (silence / `Z0` / soft clunk). Do your UI part: click sound, flash the RELOAD prompt.

That one node *is* the ammo gate — the branch from [[guide 2|Blueprint-02-First-Recoil]], packaged.

## 3. Wire reloads

Reload input event(s) → drag off `Weapon` → **Reload**. It refills the magazine, updates outputs, and gives the gun its reload feel — **rumble buzz on motor guns, the Sinden's lightest tap, never a kick**. Recoil only ever means a live round; the plugin enforces that phrasing all the way down.

Worth copying from the plugin's own range: reload on *any* non-trigger gun button **and** on offscreen shots (guns report those as clicks snapped to a screen corner — treat a click within ~12 px of a corner as an offscreen reload).

## 4. Drive the HUD from the delegates

Drag off `Weapon` and place the three bind nodes, each wired to a **Custom Event** (or use the **Assign** shortcut, which creates the event for you):

| Bind node | Payload | Typical HUD reaction |
|---|---|---|
| **Bind Event to On Ammo Changed** | `Ammo` (int) | Redraw ammo pips: loop `0..Magazine Size - 1`, filled while index `< Ammo` |
| **Bind Event to On Dry Fire** | — | Click sound, pulse the RELOAD prompt |
| **Bind Event to On Reloaded** | — | Slide-rack sound, clear the prompt |

Bind them right after **Initialize**. **On Ammo Changed** fires for every spend, every reload, and once from **Initialize** — one event covers the whole counter.

```mermaid
flowchart TD
    subgraph "BeginPlay"
        A["Construct Lightgun Weapon"] --> B["SET Weapon"] --> C["Initialize (In Subsystem = Lightgun, In Player Index = 0)"] --> D["Bind: On Ammo Changed / On Dry Fire / On Reloaded"]
    end
    E["Fire input"] --> F{"Try Fire"}
    F -->|true| G["trace, flash, sound"]
    F -->|false| H["click, RELOAD prompt"]
    I["Reload input / offscreen shot"] --> J["Reload"]
    D -.-> K["HUD: pips, prompts"]
```

## Reference: the weapon surface

| Node | Kind | Behavior |
|---|---|---|
| **Initialize** (`In Subsystem`, `In Player Index`) | call | Binds to a seat, fills the mag, first **On Ammo Changed** |
| **Try Fire** → bool | call | Live: spend + recoil + outputs, `true`. Empty: dry-fire feedback + **On Dry Fire**, `false` |
| **Reload** | call | Refill + reload feel + **On Reloaded** |
| **Get Ammo** / **Get Magazine Size** / **Is Empty** | pure | Self-explanatory |
| `Magazine Size` | variable | Default 6, clamp 1–99, per-instance editable |

One weapon per seat; two seats, two weapons ([[guide 6|Blueprint-06-Two-Players]]). The plugin's own aim test range runs on exactly this object — nothing in the demo has powers your Blueprint doesn't.
