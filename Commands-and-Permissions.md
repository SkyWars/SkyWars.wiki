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
| **/sw** **cfgdebug**  | skywars.cfgdebug   | Displays debug information to the issuer.            |

* Note: When used as `/sw cfgdebug -p`, the command automatically pastes the output to gist.github.com and gives you the url. 

### Setup
Note that these are command details. For guide on setting up using commands, go to [Command based setup](https://github.com/daboross/SkyWars/wiki/Command-based-setup).

| Command               | Permission         | Description                                          |
| :-------------------- | :----------------  | :--------------------------------------------------- |
| **/sws**              | skywars.setup      | Lists all available SkyWars setup commands. These are _not_ all sub commands, but all commands that you can use in your current situation. The list will adjust as you use the commands, so after you set something you can do the command again to see what you can use.    |
| **/sws** **start** `<Name>`   | skywars.setup      | Starts creating a new arena. This command will wipe all things you set since you last used /sws save. It is the only command you can use if you haven't already used it. |
| **/sws** **setpos1**  | skywars.setup      | Sets the first position for where to copy the arena from. This sets the first corner to your current eye position, and represents one corner of a 3d cube.
| **/sws** **setpos2**  | skywars.setup      | Sets the second position for where to copy the arena from. This sets the second corner to your current eye position, and represents the other corner of a 3d cube. The two corners should generally be oposite from eachother. |
| **/sws** **addspawn** | skywars.setup      | Adds a spawn position to the arena at your current location. The returned position is _relative to the minimum corner of the cube_. It is _not_ the absolute coordinant. After you have added a spawn position to the arena you _cannot_ change the pos1 or pos2.    |
| **/sws** **save** `-p`| skywars.setup      | Saves the configuration to file under the name you started with. This will create a `<name>.yml` file in the `plugins/SkyWars/arenas` folder. To then enable the arena you should add the name to `enabled-arenas:` in the `main-config.yml`. When `-p` is added as an option, a configuration debug is posted to gist.github.com and you are given the url. The configuration is still saved to file when `-p` is used. |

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
| skywars.cfgdebug  | OP Only           |
| skywars.setup     | OP Only           |