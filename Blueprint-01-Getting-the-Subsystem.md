*Blueprint guide 1 of 9 · next: [[Fire your first recoil|Blueprint-02-First-Recoil]]*

Everything in Lightgun Lab hangs off one object: `ULightgunSubsystem`, a **Game Instance Subsystem**. It exists automatically from game startup to shutdown — you never spawn it, never place it, never worry about it being null once a game is running. Every Blueprint guide starts from a reference to it, so this guide is thirty seconds long.

## Steps

1. Open any Blueprint that lives in gameplay (Game Instance, Game Mode, Player Controller, HUD widget — anywhere with a game context).
2. Right-click the event graph and search for `lightgun`. Under the **Game Instance Subsystems** category, place **Get LightgunSubsystem**. It's a pure node with no input pins — it finds the game instance on its own.
3. Drag off its `Return Value` pin and choose **Promote to Variable**. Name the variable `Lightgun`.
4. Wire the set into your startup path (e.g. **Event BeginPlay**) so the reference is stored once, then use the variable everywhere.

```mermaid
flowchart LR
    A["Event BeginPlay"] --> B["SET Lightgun"]
    C["Get LightgunSubsystem"] --> B
```

That's the whole guide. `Lightgun` is now your handle for firing recoil, selecting guns, binding disconnect events — all of it.

## Notes

- **Validity**: the subsystem is created with the Game Instance and torn down with it. Inside gameplay it is never null; you don't need `Is Valid` checks on the getter.
- **When to grab it**: any time after the game instance exists — `Event BeginPlay` of anything, or `Init` of a Game Instance Blueprint. If you grab it in a widget, the widget must belong to the game world (created with a valid owning player or game instance).
- **C++ equivalent**:

  ```cpp
  ULightgunSubsystem* LG = GetGameInstance()->GetSubsystem<ULightgunSubsystem>();
  ```

> **Node-name note.** Subsystem accessor nodes display the raw class name — **Get LightgunSubsystem**, matching how e.g. Enhanced Input's subsystem node appears. Every other Lightgun Lab node in these guides is titled by Unreal's standard display-name rules: the C++ name with spaces inserted at case transitions (`FireRecoil` → **Fire Recoil**, `NotifyEmptyForPlayer` → **Notify Empty For Player**). If a node doesn't turn up in search, type the C++ name without spaces — the search matches both.
