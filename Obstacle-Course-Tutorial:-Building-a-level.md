## 1. Build the level

![](https://i.imgur.com/duoUaT2.png)

This is the easy, but time consuming part. Just place the unscripted parts where you want them to be.

## 3. Game Controller

![](https://i.imgur.com/XCg8bnV.png)

The Game Controller is the prim that controls everything about your level. The philosophy of ObstacleScript is that every level is its own unique mini game with unique rulesets and code. From the script templates folder, drop Level, Rezzer, and Spawner into the Game Controller.

**WARNING: THE GAME CONTROLLER PRIM MUST BE WITHIN LISTENING RANGE OF THE ROOT PRIM. CONSIDER PLACING YOUR ROOT PRIM NEAR THE GAME CONTROLLER!**

![](https://i.imgur.com/OXAE2YC.png)

Then wear the HUD and say `debug Level` in chat to update these scripts with the latest version.

![](https://i.imgur.com/wKC6QKY.png)

Drop these 3 template scripts from the script folder into the Game Controller: `#Dialog`, `#Game`, and `#Obstacles`. Then drop any assets you want to use into the Game Controller. It's not that important that you drop the assets in immediately, but they need to be there before you play the game. If you're looking for official assets, rez the HUD to the ground (or edit linked parts and scroll down) and edit the red box.

Position yourself at the host start position. This is where the host should be teleported to once they rez the level, not the positions players should start at. Generally this should be next to the Game Controller facing it.

Then say `STARTPOS` to save it as the host start position.

## 4. Adding Assets

An Asset is a scripted object that gets spawned by the Game Controller, such as a crusher wall or tentacle.

### Crusher wall

![](https://i.imgur.com/1UFWsrk.png)

Place the crusher walls where you want them and edit their description. The first value is a vector of the wall's scale. If you resize the wall, you'll have to change this vector accordingly. The second one is a unique ID. The first crusher wall should have the ID 0, next 1, then 2 etc. The third value is a vector of where the wall should move when retracting relative to the wall's local axis. The final value is the time in seconds the wall should take to reach its destination.

![](https://i.imgur.com/PyinDQR.png)

Next type `SAVE` into chat to store all the spawned Assets in the Game Controller database. Type `LIST` to see what the database looks like. See the [home](Home) page for a full list of chat commands.

![](https://i.imgur.com/pjvlKG8.png)

Next edit the `#Obstacles` script to look like this. The _CRUSHERS_ functions are defined in the [CrusherWall obstacles header](https://github.com/JasXSL/ObstacleScript/blob/master/headers/Obstacles/CrusherWall.lsh). You can write your own algorithm if you don't want to use mine. See said header file for information on how to send commands to the walls.

### Water

![](https://i.imgur.com/SPojf4n.png)

Rez the water asset and stretch/position it to your liking. Then take a copy of it and drop it into the Game Controller.

![](https://i.imgur.com/RUKBETz.png)

Type `SAVE` to store it.


### Wall tentacles

![](https://i.imgur.com/hMKk2xM.png)

Rez them out and save them, there isn't much configuration to be done here.

![](https://i.imgur.com/IxlqIyd.png)

I suggest you use the [Trap Obstacle Header File](https://github.com/JasXSL/ObstacleScript/blob/master/headers/Obstacles/Trap.lsh) to simplify use of traps. But you're free to write your own. Here I've added a rudimentary trap handler to #Game that auto seats players on the trap when the trap is triggered. Note that having the canTrapPlayer callback always return TRUE means that the player will be immediately trapped again after unsitting. We'll go into more detail about proper trap management in the tutorial on scripting.

### Crusher tentacles

![](https://i.imgur.com/FyMAAfY.png)

The crusher tentacle description has 2 arguments. The first is a unique ID and the second is the texture. If you want to use the inflatable texture instead of the default one, put 1 as the second argument. Position and save it as per usual.

![](https://i.imgur.com/fznvhsJ.png)

I've added 2 lines to my #Obstacles script: `setInterval("TENT", 2);` in onStateEntry to set a repeating timer every 2 seconds. And `Trap$attackAll("*", [])` in the timer handler which tells all traps in the level that have the attack task defined in the [Trap Obstacle Header File](https://github.com/JasXSL/ObstacleScript/blob/master/headers/Obstacles/Trap.lsh) implemented to use their attack, whatever it may be. Normally you'd call these by ID. But since the crusher tentacle is the only trap in this stage that accepts that method, I just send out "*" to trigger all of them regardless of their ID. The seating is handled by the same trap handler we put into #Game for Wall tentacles.

### Tumbling beams

![](https://i.imgur.com/ULBvmgW.png)

Rez, position, and save the tumbling beam. Technically the tumbling beam is just a ladder. But we'll capture the ladder event and do a quick time event in #Game.

![](https://i.imgur.com/eHrxf30.png)

Here we capture the onStairSeated event and check for the name of the object the player sat on. If it's "TumblingBeam", we'll start a quick time event with the callback "TUMBL" for whenever it ends. We also capture the onPlayerQteEnded event, and if the callback was "TUMBL" and unsuccessful, unseat the player.

### Trap doors

![](https://i.imgur.com/2IcyNbf.png)

Rez it out and alter the description. See the [Trapdoor header file](https://github.com/JasXSL/ObstacleScript/blob/master/headers/Obstacles/Trapdoor.lsh) for how the description is structured. Save it as per usual.

![](https://i.imgur.com/7eCHXz7.png)

The level also uses a custom, shorter version of the trapdoor. All you have to do after editing an Asset is to take a copy and drop it into the Game Controller. Then save it as per usual.

When a user steps on the trapdoor, the `onTrapdoorTrigger( trap, label, player )` event will be raised on all scripts in the Game Controller. Capture it and send `Trapdoor$trigger( label )` in order to actually activate the trapdoor. This is part of the philosophy that each stage is a mini game on its own, and your level decides how assets should behave.

### Triggers

![](https://i.imgur.com/OcrMrGd.png)

Rez a trigger and position/resize it to your liking. Update the description. The first value is the size of the trigger, just copy the size of the box and put it there. The second is a unique ID for the trigger, which is passed to the `onTrigger( object, player, label )` level event. The final value is flags. See the [trigger header file](https://github.com/JasXSL/ObstacleScript/blob/master/headers/Obstacles/Trigger.lsh) for more info.

Next, let's tie everything together in the [Scripting Tutorial](Obstacle-Course-Tutorial%3A-Scripting).