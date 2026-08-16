*Blueprint guide 7 of 9 · previous: [[Two players|Blueprint-06-Two-Players]] · next: [[Reskinning the panels|Blueprint-08-Reskinning-Panels]]*

Recoil is the headline; this guide is everything else the hardware can say. All nodes take your `Lightgun` reference; all have `...For Player` twins.

## Notify Damaged — the "you got hit" thump

**Notify Damaged** = one rumble pulse on the gun **plus** a `P{n}_Damaged` output pulse for cabinet rigs (chair shakers, lamps). Call it where you apply damage to the player.

Per gun that feels like: a 3-pulse motor buzz (GUN4IR `F1.2.3`, OpenFIRE `F1x2x3`), one motor pulse (Blamcon `FB.1.1`), vibration (RS3 `ZZ`), the lightest solenoid tap (Sinden `U3` default) — and nothing on a GunCon 3 or mouse, where your screen shake carries it.

## Set Life — the health wire

**Set Life** (`Value`) emits the `P{n}_Life` output whenever health changes — that's its whole job today; no gun reacts to it directly. Rigs use it for health LEDs / low-health lamps. Call it alongside your health updates and forget it. (Pairs with **Set Ammo**, the same idea for the magazine — see [[guide 2|Blueprint-02-First-Recoil]].)

## Rumble Pulse — a raw buzz

**Rumble Pulse** is **Notify Damaged** minus the output — just the motor (or Sinden tap), no `P{n}_Damaged`. Use it for feel that isn't damage: menu ticks, near-miss whoosh, heartbeat at low HP. Pace yourself on Sinden: every pulse is a solenoid tap riding the shared 200 ms-paced command queue — a heartbeat effect should use the motor guns' twin only (**Branch** on the active gun's `Model`).

## Play Gun Effect — the passthrough

**Play Gun Effect** (`Effect`, string) sends a raw command to the active gun's channel, unmodified. This is the "the plugin doesn't wrap everything" escape hatch — with great power etc.; wrong strings are ignored by firmware at best.

Two worked examples:

- **Sinden shotgun rack**: `Effect` = `T2200` — a 2-shot burst, 200 ms apart: a *ka-chunk* that reads as racking a pump. Great on **On Reloaded** for a shotgun weapon. (Sinden `T` format: count then inter-shot ms.)
- **RS3 LED ammo ladder**: the RS3's fire commands `Z1`–`Z5` light its side LEDs progressively (Z5 = all). Send `Z<n>` as the magazine drains and the gun itself becomes the ammo gauge. (Or set `RS3FireCommand` once in settings and let normal fire do it.)

The string goes to whatever the seat's gun speaks — serial guns get it on their COM port, a Sinden gets it prefixed onto its TCP command (so `T2200` arrives as `1T2200`). Don't send a GUN4IR command to a Blamcon.

## Notify Reloaded — semantics per gun

**Notify Reloaded** is called by `ULightgunWeapon.Reload`; call it yourself only if you skipped the weapon object. The one promise: **it is never a kick.**

| Gun | Reload feel | Why |
|---|---|---|
| GUN4IR / OpenFIRE | 3-pulse rumble buzz | One pulse is physically imperceptible — bench-measured |
| Blamcon | Motor pulse (`FB.1.1`) | Vendor's vibration channel |
| RS3 Reaper | `ZZ` vibration | Manual's vibration command |
| Sinden | Lightest *feelable* solenoid tap (`U3` default) | No motor exists; `U1`/`U2` are below the solenoid's actuation threshold |
| GunCon 3 / mouse | Nothing | No hardware — your reload sound carries it |

No output is emitted on reload; rigs watch `P{n}_Ammo` jump back to full instead.

## Test Fire / Test Vibration — for your settings menu

**Test Fire** (**Test Fire For Player**) and **Test Vibration For Player** enter game control if needed and fire one kick / one buzz — exactly what the picker's *Test recoil* / *Test vibration* buttons call. Wire them to buttons in your own options UI so players can verify hardware without leaving a menu. Grey them out per gun capability using **Get Active Gun For Player** → **Break DetectedLightgun** → `Recoil Capable` (vibration: every recoil-capable model also does vibration in v1.0.2; GunCon 3, unknown serial, and the mouse do neither).

## Putting it together

A damage event, complete:

**AnyDamage** → apply to health → **Set Life** (`Value` = new HP) → **Notify Damaged** → your screen flash. Four nodes, and every layer of hardware a player might own — gun motor, Sinden tap, cabinet lamp — reacts in character.
