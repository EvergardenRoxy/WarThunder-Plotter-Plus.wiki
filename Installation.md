[简体中文](安装与更新)

# Installation

## Download

1. Open [Releases](https://github.com/EvergardenRoxy/WarThunder-Plotter-Plus/releases) and download the latest `WarThunderPlotterPlus-portable.exe`.
2. Put it in a **writable** folder (for example `D:\WTPlotter\`, not under `C:\Program Files`).
3. Double-click it. The app sits in the system tray and opens your browser.

Nothing to install and no game settings to change: the game serves its `localhost:8111` web map whenever it runs.

## Where your data lives

Everything is in the `data\` folder next to the EXE:

| What | Where |
| :--- | :--- |
| All matches | `data\matches.db` |
| Minimap images | `data\maps\` |
| Copies of picked replays, downloaded server replays | `data\replays\` |
| Log | `data\wt_plotter.log` |

**Backup or moving to another PC**: quit the app, copy the whole `data\` folder, and put it next to the EXE again. An hour of matches takes about 10–20 MB.

## Automatic updates

On every start the app checks GitHub for a newer release, downloads it and replaces the EXE; `data\` is left untouched. If GitHub is unreachable, the check is skipped.

To turn it off, set the environment variable `WT_PLOTTER_SKIP_UPDATE=1` before starting.

## Quitting

Click **Quit** at the top right of the page, or right-click the tray icon and choose **Quit**. Closing the browser tab does not stop capture.
