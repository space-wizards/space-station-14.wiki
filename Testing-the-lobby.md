By default the server is ran in "no lobby" mode. This means that the lobby is disabled and you're sent straight into the game when you connect to the server. This is convenient for testing of course, but if you want to actually *test* the lobby you can image why it's annoying.

To enable the lobby you need to set the config variable `game.lobbyenabled` to true. There are multiple ways to do this:
1. Edit the server config file in the server's bin folder and add `lobbyenabled=true` under a `[game]` section.
2. Pass `--cvar game.lobbyenabled=true` to the command you're using to launch the game.
3. Modify the variable mid-game by running `cvar game.lobbyenabled true` in the server console. You will have to respawn your character to reach the lobby if you connected before doing this.