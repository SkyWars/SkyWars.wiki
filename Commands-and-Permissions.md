### Commands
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

`cfgdebug` is pretty much only useful when on console, or with the -p parameter.
When used as `/sw cfgdebug -p`, the command automatically pastes the output to a gist and gives you the url.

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