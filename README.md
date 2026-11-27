# DalamudPlugins

One custom plugin repository for Kongool's Dalamud plugins.

## Install

1. In-game, open `/xlsettings` → **Experimental** → **Custom Plugin Repositories**.
2. Add this URL, tick **Enabled**, and save:

   ```text
   https://raw.githubusercontent.com/Kongool/DalamudPlugins/main/repo.json
   ```

3. Open `/xlplugins` and install a plugin.

## Plugins

| Plugin | Internal name | Source |
|---|---|---|
| Mercury | `Mercury` | [Kongool/Mercury](https://github.com/Kongool/Mercury) |
| Parcae | `AutoFateGrind` | [Kongool/Parcae](https://github.com/Kongool/Parcae) |
| Fatum | `Fatum` | [Kongool/Fatum](https://github.com/Kongool/Fatum) |
| Heat Monitor Dock | `HeatMonitorDock` | [Kongool/HeatMonitor](https://github.com/Kongool/HeatMonitor) (needs the Heat Monitor desktop app from its releases) |

## Publishing an update

After publishing a plugin's GitHub release, update its entry in `repo.json`: `AssemblyVersion` and the three `DownloadLink*` URLs. Dalamud offers the update once this file changes on `main`.
