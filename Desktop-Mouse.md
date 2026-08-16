No gun, no problem — the desktop mouse is a first-class citizen twice over: the classic fallback in single player, and a deliberate **aim-only second player** in two-player mode. It's also the honest baseline for developing a lightgun game on a desk with no hardware plugged in.

## Single player: "Play with mouse only (no lightgun)"

The picker's last option. Aim is the classic merged OS cursor — every pointing device is "the mouse", pointer ballistics feel native, and the raw input router deliberately stays off. Trigger = left click; every non-trigger button (right, middle, thumb) reloads; so does any keyboard key; and a click in an extreme screen corner counts as an offscreen-shot reload, mirroring how guns report offscreen pulls.

Picker status: `Mouse aiming, no recoil hardware.` — the Test buttons grey out.

## Two player: "Desktop mouse (aim only)"

In two-player mode the mouse becomes a pickable *seat*, so any gun-plus-mouse mix works. Only one seat can be the desktop mouse — once a player picks it, the other dropdown stops offering it, because there is only one merged pool of desk mice to draw from. It's routed properly this time: the raw router drives it from **unmatched relative mice** — any mouse that isn't correlated to a gun steers this seat, and never a gun's seat. The offer is controlled by `bAllowMouseAsGun` (default on).

What the seat gets:

- Its own crosshair in its player color, ammo pips, status line, hit rings, RELOAD indicator.
- Its own `ULightgunWeapon` magazine and the full ammo-gate loop — dry fires and all. It simply feels nothing.
- Its own outputs (`P2_Ammo`, `P2_CtmRecoil`…), so a rig could still rumble a chair.

The desk keyboard reloads **P1** (it's uncorrelated — no device identity ties it to a seat), so a mouse-seat P2 reloads with their spare mouse buttons or an offscreen shot.

## Persistence quirk worth knowing

P2's pick persists as "desktop mouse" by default (`bPreferredP2IsMouse=True`), so a returning two-player session seats P1's remembered gun and a mouse P2 until you say otherwise. All persistence keys live in [[guide 9|Blueprint-09-Settings]].

## What it will never do

Steer a gun player. The correlation rules only hand *unmatched relative* devices to the mouse seat, and gun seats only accept their own correlated hardware (or, for a GunCon 3, an adopted virtual-driver device). A desk mouse nudged mid-firefight cannot yank anyone's crosshair — that's the "device-locked" guarantee described in [[Core Concepts|Core-Concepts]].
