Quick brain dump for how to modify the map:

1. Start both client and server.
2. Connect to server with client.
3. Run `addmap 2 false` and then `loadbp 2 Maps/stationstation.yml` in the **server console**. This will load the map into an "editing" state for you.
4. In your client, open the console and run `aghost` then `tp 0 0 2` to get into the map you just loaded.
5. Make all the changes you want with the regular admin tools.
6. In the server console, run `savebp 4 foo.yml` and the map should be saved to `RobustToolbox/bin/Server/data/foo.yml`

