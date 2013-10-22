### Main config - main-config.yml
This file is located at `plugins/SkyWars/main-config.yml`.

#### `config-version`
* default: `1`
* description: This value should _not_ be changed. It is used to keep track of configuration version.

#### `debug`
* default: `false`
* possible values: `true`, `false`
* description: This enables various debugging in SkyWars. It hasn't been used much yet, but will be in future.

#### `arena-order`
* default: `RANDOM`
* possible values: `ORDERED`, `RANDOM`
* description: This is the order at which arenas are chosen. In the `RANDOM` order, when a new game starts a random arena is chosen from the enabled arenas. In the `ORDERED` order, the arenas are chosen in the order they are listed in under `enabled-arenas:`

#### `message-prefix`
* default: `'&8[&cSkyWars&8]#B '`
* possible values: Any string, as long as it is surrounded by `''`.
* description: This is the prefix displayed before all SkyWars messages. The actual messages are defined for each arena, but this prefix is displayed before them.

#### `save-inventory`
* default: `true`
* possible values: `true`, `false`
* description: Enabling this enables saving of inventory and restoring when the game is over. When `false`, SkyWars will clear the inventories of all players in each game on start and finish.
  
  Note that if the server crashes or is force shut down in the middle of a game without disabling SkyWars, SkyWars will _not_ restore the inventories of the players that were in the game when you start the server back up again.

#### `enabled-arenas`
* default: ```
- skyblock-warriors```
* possible values: Any list of arenas. For each value entered into this list there must be a file `plugins/SkyWars/arenas/<name>.yml`, where `<name>` is the value in the enabled-arenas list.
  
  This list contains all enabled arenas, and each new game will have one of the arenas, order is determined by `arena-order`.

#### `points`

##### `enable-points`
* default: `true`
* possible values: `true`, `false`
* description: Whether to enable keeping track of points or not. Points will be stored in the `plugins/SkyWars/score.json` file if enabled.
  
  Note that the only way to use these points is to add them to the chat format. When using a chat formatting plugin such as EssentialsChat, `{SKYWARS.USERPOINTS}` will be replaced with the user's current score. The regex is also case-insensitive, so `{skywars.userpoints}` should also work.

##### `win-point-diff`
* default: `7`
* possible values: Any positive or negative number. Must be an integer (can't be something like `1.1`).
* description: This is the amount of points added to someone's score when they win a game.

##### `death-point-diff`
* default: `-2`
* possible values: Any positive or negative number. Must be an integer (can't be something like `1.1`).
* description: This is the amount of points added to someone's score when they die in an arena.

##### `kill-point-diff`
* default: `1`
* possible values: Any positive or negative number. Must be an integer (can't be something like `1.1`).
* description: This is the amount of points added to someone's score when they kill someone else inside an arena.

#### `command-whitelist`

##### `whitelist-enabled`
* default: `true`
* possible values: true or false
* description: Whether or not to filter commands when players are in a SkyWars game.

##### `treated-as-blacklist`
* default: `false`
* possible values: true or false
* description: Whether or not to treat the whitelist as a blacklist. If this is true, then all commands in the 'whitelist' will be blocked, and all other commands will be allowed.

##### `whitelist`
* default:
  ```- /skywars
  - /sw
  - /me```
* possible values: Any list of commands
* description: This gives a list of commands that will be allowed during the game. If treat-as-blacklist is true, then these commands will be blocked. Otherwise all commands other than these will be blocked.