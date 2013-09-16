## Features
* Automatically create new arenas every time enough people join the queue.
* Have *as many arenas* going at the same time as you want!
 * Whenever the configured amount of people in the queue (default to 4), a new arena is created automatically!
 * There is no limit besides your server's capacity to how many arenas SkyWars can create.
* Teleports people to lobby location when they leave or die.
* When players walk near a set portal, they will be automatically added to the queue.
* Clears player inventories when the join a game and when the leave.


### Full credit for the default map, Skyblock Warriors, goes to [SwipeShot][ss].

   [ss]: http://www.youtube.com/user/SwipeShot

## Installation
* Make sure your server is running Java 7.
* Download the correct SkyWars jar file for your server version.
 * 1.6.2 servers should download SkyWars.jar
 * 1.5.2 servers should download SkyWars-1.5.2.jar
* Put the downloaded jar in your plugins/ directory.
* Restart your server. SkyWars will automatically create 2 new worlds. SkyWarsBaseWorld and SkyWarsArenaWorld.
* Go to where you want the lobby to be and use `/sw setlobby`. The lobby must be set in order for games to be started.
Those are the steps for basic configuration.

#### Portuguese Tutorial
[Ligação para tutorial AbsintoJ feito](http://www.youtube.com/watch?v=hYTq39Iomz0)

## SkyWars Worlds
### SkyWarsBaseWorld
* This is the default world that the arena is copied from. If there are no enabled arenas who's origin boundaries are in this world, it will not be loaded.

### SkyWarsArenaWorld 
* This world is where all arenas are kept. It holds no data, and can be deleted at any time the server is not running without losing anything.

## Source code
* Source code available at https://github.com/daboross/SkyWars

### [Commands and Permissions](https://github.com/daboross/SkyWars/wiki/Commands-and-Permissions)

## Plugin Metrics / Statistics
<center>[![Plugin Metrics](http://api.mcstats.org/signature/SkyWars.png)](http://mcstats.org/plugin/SkyWars)</center>
#### Note that at the time of writing, this is a bit messed up.

## Drawbacks
Players will loose all items in their inventories when the game starts.

Requires Java version 7. Will __not__ work with java 6.

## Bugs, Features, and Questions
We use the github issue tracker for all bugs, features, and questions.

See [submitting a ticket](submitting-a-ticket)

   [submitting-a-ticket]: https://github.com/daboross/SkyWars/wiki/Submitting-a-ticket