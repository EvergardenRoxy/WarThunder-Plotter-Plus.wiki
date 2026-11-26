[简体中文](游戏录像)

# Game Replays

The game saves a `.wrpl` replay of every match in its `Replays` folder. Importing them adds a **replay report** to the match and shows what 8111 cannot.

| | 8111 live recording | Game replay |
| :--- | :--- | :--- |
| Your and allied tracks | ✓ | ✓ |
| Enemy units | only while spotted | all |
| Player names, vehicles | only yours | everyone's |
| Score, kills, assists, deaths | — | ✓ |
| Kill log, chat | feed text only | ✓ |

## Importing

On the **Matches** page, expand **Import game replays** and pick one:

- **Whole replay folder**: enter the game's `Replays` folder (for example `D:\WarThunder\Replays`) and click **Import new replays**. Already imported replays are skipped and a hundred replays take under a second, so you can click it after every session.
- **Pick files**: choose any `.wrpl` files (multiple allowed) or a server replay folder, then click **Import selected replays**. Copies are kept in `data\replays\`. Picking a single replay opens its match directly.
- **Server replay**: enter the 16-digit session id or a link ending with it and click **Download and import**. Server replays cover the whole battle (a local replay stops when you leave), but are only kept for a while.

Replays are merged with the 8111 recording of the same match automatically (matched by start time).

## Viewing

- Matches with a replay carry a **Replay** badge; click **Scores** to expand both teams' results in the list.
- Inside a match, click **Report** at the top right: every player's results, the kill log and chat.
- The first open parses the replay fully, usually a few seconds (longer for long matches); later opens are instant.

## Matches with only a replay

They can be played back too: ground battles rebuild tanks and aircraft, air battles every aircraft (AI included), naval battles ships and aircraft. Replays do not say a vehicle's class, so ground units use the medium tank icon and ships a generic ship icon.

Matches that already have an 8111 recording keep their 8111 tracks; the replay only adds the report.

## Notes

- **Test drives and the shooting range have no replays**, only 8111 recordings.
- The newest replay may fail while the game is still writing it; import again a bit later.
- If a replay file is deleted or moved, the imported scores stay, but a match never opened can no longer get its kill log and tracks.
