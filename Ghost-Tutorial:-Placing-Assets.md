# Installing assets into the level

_Note: Refer to the wiki index page for help editing the spawn database._

All items are spawned from the monitor prim. Many of the Phasmophilia props are also loaded remotely from the HUD when you rez the level. As such, in order to prevent any alterations, you will need to rename any altered objects. But feel free to just use the built in assets. This tutorial will focus on you doing exactly that.

### Props
1. Rez the prop where you want it, and type SAVE to save it.

### Doors

1. Same as props except you can change the description. See [Custom Assets](Ghost-Tutorial:-Custom-Assets) for more info about the description. Save these by saying `SAVE sys` to make sure they spawn before players are allowed outside the start point.

### Lights

1. Rez the lights you want in a room, and then rez a light switch.
2. Lights use full names instead of short names. Set the description of the lights and light switch to `$["Fullname"]` ex: `$["Kitchen"]`
3. Save your lights using `SAVE lights` to make sure they spawn before players are allowed outside the truck.
3. Test your lights by using the SPAWN command.

### Static

Static assets (such as furniture) that you can't link due to linkset restrictions can be added to the _STATIC_ spawn group via `SAVE _STATIC_`. Static won't be auto cleaned up with the CLOSE command while developing, and will only be spawned once between rounds.

A few notes about non-scripted special cases:
- Bed: Some ghost events will only work near a bed. Use the description `BED$<0,.3,-0.056>$<0,-1,0>` where the first value is the top center position of the blanket relative to the mesh, and the second a vector pointing towards the foot of the bed.

### Custom ghost events

"Sittable" Custom ghost events can be added as well. Currently this only involves the "Ghosthands Evt" asset. Make sure it's in the monitor, then place it below the level and just save it using the `SAVE sys` command.

### Required assets

There are a few assets required by the game for affixes and such that each level must have.

1. Punishment devices: Currently "Kittelskrev", "BondageChair", and "Wandmachine". You'll need to add 4 of these to the level. You can use any number of the same one, but I usually add 2 of each. Save them with `SAVE sys`.
2. Weegieboard: You should place these at multiple locations. Just make sure to save them with `SAVE OUIJA`. 
3. Vibrator: You should place these at multiple locations. Save with `SAVE VIB`.
4. Closet junk: Used in the "fewer hiding places" affix. Save with `SAVE CJ`.
5. Breaker: Place only one. Save with `SAVE sys`
6. STATBOARD: Place in the truck and `SAVE sys`
7. GHOST_BOARD: Place in the truck and `SAVE sys` to an empty group.

### Rotating the truck

Edit the #AUX script and modify the DOOR_START_ROT define.

### Template script customizations

GhostAux:

* `#define DOOR_OPEN_SOUND <uuid>` replaces the truck door opening sound when the level has completed loading.
* `#define DOOR_CLOSE_SOUND <uuid>` replaces the truck door closing sound when loading begins or the level is finished.
* `#define DOOR_OPEN_SOUND_B <uuid>` should be the same as DOOR_OPEN_SOUND, I think this one is used when the level is finished, and the other when it starts.
* `#define TRUCK_SOUNDSPACE <uuid/soundspace label>` Soundspace to have in the truck once the level has loaded, defaults to "ni".
* `#define TRUCK_SOUNDSPACE_TRAVEL <uuid>` truck "moving" sound while loading level.
* `#define TRUCK_START_SOUND <uuid>` engine on sound when players leave.
* `#define GHOST_OBJ <name>` Lets you replace the ghost model, default is "Gimp". The ghost object must be present in the monitor.

