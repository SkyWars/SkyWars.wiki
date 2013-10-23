### Main
| Command               | Permission         | Description                                          |
| :-------------------- | :----------------  | :--------------------------------------------------- |
| **/sw**               | N/A                | Lists all available SkyWars commands                 |
| **/sw** **join**      | skywars.join       | Joins the queue for the next game                    |
| **/sw** **leave**     | skywars.leave      | Removes you from the queue and any arenas you are in |
| **/sw** **lobby**     | skywars.lobby      | Teleports you to the lobby location                  | 
| **/sw** **setlobby**  | skywars.setlobby   | Sets the lobby location                              |
| **/sw** **setportal** | skywars.setportal  | Sets a new portal at your current location           |
| **/sw** **version**   | skywars.version    | Displays information about this plugin               |
| **/sw** **status**    | skywars.status     | Displays information on the current status           |
| **/sw** **cancel**    | skywars.cancel     | Force stops a currently running game of the given ID |
| **/sw** **report**    | skywars.report     | Generates and submits a report.                      |

* Note: /sw report will submit Server Software, Server Version, plugin information and all configuration information to gist.github.com, then give you a URL link to the data. This is usually useful for debug information.

### Setup
Note that these are command details. For guide on setting up using commands, go to [Command based setup](https://github.com/daboross/SkyWars/wiki/Command-based-setup).

| Command               | Permission         | Description                                          |
| :-------------------- | :----------------  | :--------------------------------------------------- |
| **/sws**              | skywars.setup      | Lists all available SkyWars setup commands. These are _not_ all sub commands, but all commands that you can use in your current situation. The list will adjust as you use the commands, so after you set something you can do the command again to see what you can use.    |
| **/sws** **start** `<Name>`   | skywars.setup      | Starts creating a new arena. This command will wipe all things you set since you last used /sws save. It is the only command you can use if you haven't already used it. |
| **/sws** **setpos1**  | skywars.setup      | Sets the first position for where to copy the arena from. This sets the first corner to your current eye position, and represents one corner of a 3d cube.
| **/sws** **setpos2**  | skywars.setup      | Sets the second position for where to copy the arena from. This sets the second corner to your current eye position, and represents the other corner of a 3d cube. The two corners should generally be oposite from eachother. |
| **/sws** **addspawn** | skywars.setup      | Adds a spawn position to the arena at your current location. The returned position is _relative to the minimum corner of the cube_. It is _not_ the absolute coordinant. After you have added a spawn position to the arena you _cannot_ change the pos1 or pos2.    |
| **/sws** **save** | skywars.setup      | Saves the configuration to file under the name you started with. |
* Note: The /sws command descriptions are brief. If you want a guide on how to use them, check out [Setting up a new arena](https://github.com/daboross/SkyWars/wiki/Setting-up-a-new-arena).

### Permissions
| Permission        | Defaults to       |
| :---------------- | :---------------- |
| skywars.join      | Everyone          |
| skywars.leave     | Everyone          |
| skywars.lobby     | Everyone          |
| skywars.version   | Everyone          |
| skywars.status    | Everyone          |
| skywars.setlobby  | OP Only           |
| skywars.setportal | OP Only           |
| skywars.cancel    | OP Only           |
| skywars.report    | OP Only           |
| skywars.setup     | OP Only           |