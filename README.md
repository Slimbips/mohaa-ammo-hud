# OpenMoHAA ammo HUD

Modern ammo panel for [OpenMoHAA](https://github.com/openmoh/openmohaa) (Medal of Honor: Allied Assault).

- Dark translucent panel, large clip digits, smaller reserve
- Weapon name, fire mode, per-weapon silhouette, magazine ticks
- Stock `hud_ammo_*` menus overridden for every Allied / Axis weapon

Requires your own copy of the game. This repo is **only** the HUD overlay — no Pak files or game binaries.

Related overlays: [health](https://github.com/Slimbips/mohaa-health-hud) · [score](https://github.com/Slimbips/mohaa-score-hud) · [compass](https://github.com/Slimbips/mohaa-compass-hud)

## Install (loose files)

Copy into `main/` of the game **or** `%APPDATA%\openmohaa\main\` (Roaming is loaded first):

```
ui/hud_ammo_*.urc
scripts/hud_ammo.shader
textures/hud/ammo_*.tga
```

URC changes need a **full game restart**. `vid_restart` does not reload these menus.

## cgame (live clip / reserve digits)

Drop `src/cgame_ammo_hud.c` into OpenMoHAA `code/cgame/` and hook it:

`cg_local.h`

```c
void CG_AmmoHud_Init(void);
void CG_AmmoHud_Frame(void);
```

`cg_main.c` (end of `CG_Init`)

```c
CG_AmmoHud_Init();
```

`cg_drawtools.cpp` (start of `CG_Draw2D`)

```c
CG_AmmoHud_Frame();
```

Build **x86** `cgame.dll`. Close the game before overwriting the DLL.

Clip = `STAT_CLIPAMMO` when `STAT_MAXCLIPAMMO` > 0, else total ammo. Reserve = leftover ammo. Digits are left-aligned `32×64` sprites (`textures/hud/ammo_digit_*`).

## Spectator

The ammo panel is hidden in spectator (including follow). That is a **client** change in `cl_ui.cpp`, not cgame — see `src/cl_ui_ammo_spectator.md`. Rebuild `openmohaa.exe` (and ship `renderer_opengl1.dll` if the client loads the renderer as a DLL).

## Silhouettes

Source PNGs live in `textures/weapon/`. Regenerating HUD textures:

```
python tools/_hud_ammo_gen.py
```

Edit that script if you add a new weapon PNG — it writes roaming + stock `main/` and the URC overrides.

## Layout (356×116, align right bottom)

| Element | notes |
| --- | --- |
| Panel | `340×100`, black ~43% opacity |
| Clip | `32×64` digits at `34 / 66 / 98` |
| Reserve | `16×32` digits |
| Fire mode | `64×16` (same width as a two-digit clip like **20**) |
| Weapon icon | `164×52` |
| Ticks | horizontal `statbar`, `textures/hud/ammo_pip` |
