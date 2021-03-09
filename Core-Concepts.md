# The library

### Core

### Headers

### Modules

### Local 

### Resources

### Obstacle headers


# The HUD

The HUD is mostly used as an RLV relay, visual effects, and quick time events. The gameplay is controlled by the level controller.

### Examples

* The pink bar in the obstacle courses are created by the level going "Create a bar with this color, and set the percentage value to this". It's just a visual effect and the HUD doesn't have any information of what the HUD does or not.

# Methods

Methods are a way of communicating with a specific script directly. Methods are called through the `runMethod` function, but are usually abstracted away in header files to easy to use macros such as `Rlv$exitMouselook( target )`. Methods can be run either within a linkset, or between objects.

# Events

Unlink methods, events can be captured by every script in a linkset. They're raised internally within the linkset. In order to have an external script raise a method you need to do that through an external input such as a method or built in event. The standard SL events are also events.

### ObstacleScript Events

ObstacleScript events are raised by using `raiseEvent`, and can be captured through an if statement (commonly you'd make event handler macros).

For an instance you could manually use: `handleEvent( "Level", LevelEvt$mainMenu ) ...code... end`, or use the built in macro `onLevelMainMenu() ...code... end`

### LSL Events

Since ObstacleScript wraps everything between two includes, using one singular event handler. You can't add the default event handlers the normal way of ex: `touch_start( integer total ){}`, but you have to make a define at the start of the script that you want to use it. Ex: `#define USE_TOUCH_START`. This allows you to use the ObstacleScript event handler `onTouchStart( total ) ...code... end`

[See a list of implemented LSL events here.](https://github.com/JasXSL/ObstacleScript/blob/master/local/events.lsl)


# Level DB

Todo



# Assets

An asset is considered an item that's spawned by the level. These all rely on the Portal script to link them to the level database.

The core philosophy of xMod is that the level controller (the board that controls the game) should have as much control over the gameplay as possible. Usually the Assets (such as the obstacle course obstacles) will take commands from this central controller, and/or send events to the main controller when something happens.

### Examples: 

* The crusher walls in the obstacle course levels won't move on their own. The level controller tells them when they should move, and their description tells them how they should move.
* The wall tentacles send a message to the level controller when someone collides with them. The level then tells the tentacle to grapple that player.

Exceptions can be used when an item needs as quick of a reaction time as possible, or when offloading their behavior to the level controller would eat too much script memory (such as the shimmy walls).


# Asset Injections

Items can be injected into the players HUDs by the level controller. Todo.


# Helpers
