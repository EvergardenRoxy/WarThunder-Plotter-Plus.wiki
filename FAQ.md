[简体中文](常见问题)

# FAQ

### The app is running but the map stays empty

8111 only has data once you are in a match. In the hangar or loading screen the page waits and refreshes when the match starts. If it is still empty mid-match, open `http://localhost:8111` in your browser to check the game's own web map.

### It says "Unknown map"

After a game update a minimap image can change and the app no longer recognizes it. Tracks are still recorded, just without a map name. Unrecognized maps are logged in `data\missing_map_hashes.log`; attach that file and a replay of the same match in an [issue](https://github.com/EvergardenRoxy/WarThunder-Plotter-Plus/issues) and the next version will know it.

### Enemy tracks keep breaking up

8111 only reports enemies your team can see. To see every enemy unit, import that match's [game replay](Game-Replays).

### Test drive / shooting range matches have no replay

The game does not save replays for them; those matches only have 8111 recordings.

### Nothing changed after importing a replay

Matches with an 8111 recording keep their tracks; the replay adds the report. Click **Report** at the top right of the match, or expand **Scores** in the list.

### Can I watch from a tablet or another PC?

Yes, start it on your LAN address:

```text
WarThunderPlotterPlus-portable.exe watch --host 0.0.0.0 --port 5000
```

Then open `http://<this PC's LAN IP>:5000` on the other device. There is no login, so anyone on that network can view and delete matches; only do this on a trusted network.

### Is this cheating?

The app only reads the game's official local web map (what you see when you open `localhost:8111` in a browser) and the replay files the game saves. It does not read memory, inject anything or modify game files.

### How do I delete a match?

Click the trash can at the right of its row in **Matches**.

### The app shows an error or crashes

Attach `data\wt_plotter.log` to an [issue](https://github.com/EvergardenRoxy/WarThunder-Plotter-Plus/issues).
