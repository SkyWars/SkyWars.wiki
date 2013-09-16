# SkyWars - Automated arena minigames!
* Have a map you want to play on your server such as [Skyblock Warriors][pmc-skywars]?
* Ever wanted to automatically run an *unlimited* number of arenas and different configurations on your server?
* If so, then SkyWars is for you!

   [pmc-skywars]: http://www.planetminecraft.com/project/skyblock-warriors---4-skyblocks-4-teams-1-winner/

***

## <center>Features</center>
* Automatically create new arenas every time enough people join the queue.
* Have *as many arenas* going at the same time as you want!
* * Whenever the configured amount of people in the queue (default to 4), a new arena is created automatically!
* * There is no limit besides your server's capacity to how many arenas SkyWars can create.
* Teleports people to lobby location when they leave or die.
* When players walk near a set portal, they will be automatically added to the queue.
* Clears player inventories when the join a game and when the leave.

***

### Full credit for the default map, Skyblock Warriors, goes to [SwipeShot][ss].

   [ss]: http://www.youtube.com/user/SwipeShot

***

## <center>Installation</center>
* Make sure your server is running Java 7.
* Download the correct SkyWars jar file for your server version.
* * 1.6.2 servers should download SkyWars.jar
* * 1.5.2 servers should download SkyWars-1.5.2.jar
* Put the downloaded jar in your plugins/ directory.
* Restart your server. SkyWars will automatically create 2 new worlds. SkyWarsBaseWorld and SkyWarsArenaWorld.
* Go to where you want the lobby to be and use `/sw setlobby`. The lobby must be set in order for games to be started.
Those are the steps for basic configuration.


### Portuguese Tutorial
[Ligação para tutorial AbsintoJ feito](http://www.youtube.com/watch?v=hYTq39Iomz0)

***

## <center>SkyWars Worlds</center>
### SkyWarsBaseWorld
* This is the default world that the arena is copied from. If there are no enabled arenas who's origin boundaries are in this world, it will not be loaded.

#### SkyWarsArenaWorld 
* This world is where all arenas are kept. It holds no data, and can be deleted at any time the server is not running without losing anything.

***

## <center>Commands</center>
| Command               | Permission         | Description                                          |
| :-------------------: | :---------------:  | :--------------------------------------------------: |
| **/sw**               | N/A                | Lists all available SkyWars commands                 |
| **/sw** **join**      | skywars.join       | Joins the queue for the next game                    |
| **/sw** **leave**     | skywars.leave      | Removes you from the queue and any arenas you are in |
| **/sw** **lobby**     | skywars.lobby      | Teleports you to the lobby location                  | 
| **/sw** **setlobby**  | skywars.setlobby   | Sets the lobby location                              |
| **/sw** **setportal** | skywars.setportal  | Sets a new portal at your current location           |
| **/sw** **version**   | skywars.version    | Displays information about this plugin               |
| **/sw** **status**    | skywars.status     | Displays information on the current status           |
| **/sw** **cancel**    | skywars.cancel     | Force stops a currently running game of the given ID |

****
## <center>Permissions</center>
| Permission        | Defaults to       |
| :---------------: | :---------------: |
| skywars.join      | Everyone          |
| skywars.leave     | Everyone          |
| skywars.lobby     | Everyone          |
| skywars.version   | Everyone          |
| skywars.status    | Everyone          |
| skywars.setlobby  | OP Only           |
| skywars.setportal | OP Only           |
| skywars.cancel    | OP Only           |

****
## <center>Source code</center>
* Source code available at https://github.com/daboross/SkyWars

****
## <center>Plugin metrics / Statistics</center>
<center>>[![Plugin Metrics](http://api.mcstats.org/signature/SkyWars.png)](http://mcstats.org/plugin/SkyWars)</center>
### Note that at the time of writing, this is a bit messed up.

****
## <center>Drawbacks</center>
Players will loose all items in their inventories when the game starts.

Requires Java version 7. Will __not__ work with java 6.

****
## <center>Bugs, Feature Requests and Questions</center>
* [The github issue tracker](https://github.com/daboross/SkyWars/issues) is used for all new features and bugs.
* You can post questions about the plugin there as well!
* It is a lot easier to keep track of individual issues in the issue tracker than in the comments.