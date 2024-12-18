# Installing assets into the level

_Note: Refer to the wiki index page for help editing the spawn database._

All items are spawned from the monitor prim. Many of the Phasmophilia props are also loaded remotely from the HUD when you rez the level. As such, in order to prevent any alterations, you will need to rename any altered objects. But feel free to just use the built in assets. This tutorial will focus on you doing exactly that.

### Props
1. Rez the prop where you want it, and type SAVE to save it.

### Doors

1. Same as props except you can change the description. See [Custom Assets](Ghost-Tutorial:-Custom-Assets) for more info about the description.

### Lights

1. Rez the lights you want in a room, and then rez a light switch.
2. Lights use full names instead of short names. Set the description of the lights and light switch to `$["Fullname"]` ex: `$["Kitchen"]`
3. Test your lights by using the SPAWN command.

### Custom ghost events

"Sittable" Custom ghost events can be added as well. Currently this only involves the "Ghosthands Evt" asset. Make sure it's in the monitor, then place it below the level and just save it using the SAVE command, no group is needed.

### Required assets
1. Punishment devices: Add to empty group.
2. Ouija boards: Add to OUIJA.
3. Vibrator: Add to VIB.
4. Closet junk: Add to CJ.
5. Breaker: Add to empty.
6. STATBOARD: Add to empty.
7. GHOST_BOARD: Add to empty.

# Using a different ghost.


