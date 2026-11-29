# Lily's Beam Emporium

An addon for **FTL: Multiverse** that adds roughly a hundred beam weapons, thirty augments, the Siren transport ships, events and two music tracks. Version 1.6.4; it is a patch layer over Multiverse, not a standalone mod, and nothing here runs without Multiverse and Hyperspace underneath it.

## What it does

The roster in `data/blueprints.xml.append` is 114 `<weaponBlueprint>` blocks, 100 of them `<type>BEAM</type>`, in four families:

- **Toggle beams** (`LILY_BEAM_TOGGLE_SUNSET_*`, `_EVENTIDE_*`, `_AKATSUKI_*`, `_SYRINGE_*`). Every mode is its own blueprint, e.g. `'Sunset' Beam [Hullbust]`: damage 1, `hullBust 1`, cooldown 15, 2 power, `length 100`, "2x damage in systemless rooms".
- **Focus pinpoints** (`LILY_FOCUS_ION_1/2`, `_HEAVY`, `_CHAIN`, `_FIRE`, `_STUN`, `_BIO`, `_PHASE`, `LILY_FOCUS_PIERCE_*`, `LILY_FOCUS_HACK`, `_POPPER`, `_CIWS`).
- **Siren beams** (`LILY_BEAM_SIREN_1..4`, plasma, fire, lock, each with `_CHAOS` and `_ELITE` upgrades), also mounted as the Siren transports' artillery.
- One-offs: howitzer, shotgun, scissors, cyclotron, frost, amp siphon, five-colour Exonet cores.

Ten `shipBlueprint`s cover the Siren Transport in numbered, Multiverse, Rhyme, Her and wrecked forms plus a Fed Beam Battleship. Of the thirty `augBlueprint`s, `LILY_COMBAT_AFTERBURNER` adds 20 evade per afterburner stack in `script_lily_augments.lua`. `dialogue.txt` and `script_lily_events.lua` carry the Lily NPC and shop chain.

## How it works

All content is data patching plus eight Hyperspace Lua scripts. `data/hyperspace.xml.append` declares `^1.20.0` and registers the scripts with `mod-append:script`; `data/autoBlueprints.xml.append` makes 804 `mod-append` insertions that place the weapons in stores, loot and enemy loadouts.

Behaviour is in `data/scripts_lily/script_lily_weapons.lua` (1466 lines), which hooks `Defines.InternalEvents`:

- `DAMAGE_BEAM` looks the firing blueprint up by name in tables (`disintegrators`, `frostBeams`, `chaosfire`, `specalWidthBeams`, `popDamagePinpoints`) and edits each room hit. Siren beams add up to 4 bonus hull damage to rooms that already have a breach; the frost beam zeroes a room's oxygen (`ModifyRoomOxygen(roomId, -999)`) and calls `LockdownRoom`.
- `PROJECTILE_INITIALIZE` sets `projectile.speed_magnitude = 1 / longPins[name]` (5 for most focus beams, 15 for Hack), so a pinpoint beam crawls across the hull instead of crossing it in a frame:

```
script.on_internal_event(Defines.InternalEvents.PROJECTILE_INITIALIZE, function(projectile, blueprint)
    if blueprint and longPins[blueprint.name] then
        projectile.speed_magnitude = 1 / longPins[blueprint.name]
    end
end)
```

- `PROJECTILE_FIRE` spawns extra beams through `spaceManager:CreateBeam` for shotgun and multi-barrel weapons, with randomised offsets onto neighbouring tiles.
- `SHIP_LOOP` runs the CIWS: it collects valid enemy drones, missiles and projectiles, solves the intercept with `find_collision_point` (law of sines against target velocity) and fires a beam at the predicted point on its own delay.

## Install

There is no build step and no `.ftl` or `.zip` in the repository. The tree is the unpacked addon (`mod-appendix/metadata.xml` plus `data/*.xml.append` and assets); copy the folder into FTL's `mods` directory next to FTL: Multiverse and enable it in Multiverse's mod loader. Requires FTL: Multiverse with Hyperspace 1.20.0 or newer.

## Notes

The language label says Lua, but the bulk of the repo is art: 116 `.aseprite` files (101 MB), 483 PNGs (30 MB), 7 PSDs (17 MB) and 64 GIF previews, with 23 MB of audio. The Lua itself is 128 KB across eight files. There are no tests. Release history is kept in `changelog.txt` from 0.0.1 (2025-06-29); several commented-out debug blocks remain in the scripts.

Addon to FTL: Multiverse by msbinarylily.
