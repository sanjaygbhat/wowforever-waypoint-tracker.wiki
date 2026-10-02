[Home](https://github.com/sanjaygbhat/wowforever-waypoint-tracker/wiki) · [Install & quick start](https://github.com/sanjaygbhat/wowforever-waypoint-tracker/wiki/Installation-and-Quick-Start) · [Commands & options](https://github.com/sanjaygbhat/wowforever-waypoint-tracker/wiki/Commands-and-Options) · [Troubleshooting](https://github.com/sanjaygbhat/wowforever-waypoint-tracker/wiki/Troubleshooting-and-Compatibility) · [Discoveries & privacy](https://github.com/sanjaygbhat/wowforever-waypoint-tracker/wiki/Discoveries-Privacy-and-Contributing)

# Troubleshooting & Compatibility

## Check the installation first

This release targets **World of Warcraft: Forever 1.60.1**, addon interface **16001**. Select the Forever release in your addon manager. During the beta, check the `_classic_beta_/Interface/AddOns` folder rather than another game installation.

Make sure both **WaypointTracker** and **WaypointTracker_Data** are enabled, and that their TOC files sit directly inside those folders. A ZIP wrapper folder adds an unwanted extra level. Restart the game after first installing the folders.

## The arrow is missing

1. Set a destination with `/way 42 65` or **Set Waypoint** in `/wp`.
2. Check **Show the arrow**. Review **Hide during combat** and **Hide on flight paths** if it disappears only in those situations.
3. Use **Reset** or **Esc → Edit Mode** if the arrow has moved off screen.
4. A completed waypoint is removed by default. Set another destination or change the arrival options.

If the window opens without a waypoint, its preview arrow lets you adjust placement and size.

## Find has no database or misses a result

Check that **WaypointTracker_Data** is installed and enabled. The database loads on demand when Find first opens. Try the **All** tab, clear the zone/faction filters and search part of the name. Forever quest names are learned from the game in the background during the first minutes of play.

Find combines shipped data with your local observations and shared discoveries. To fix an incorrect spawn, select the result and use **Wrong spot? Correct it**. Details are in [Discoveries & Privacy](https://github.com/sanjaygbhat/wowforever-waypoint-tracker/wiki/Discoveries-Privacy-and-Contributing).

## A chat command opens another addon

Waypoint Tracker leaves existing `/way` registrations alone. Open its window with `/wp`, or use its own commands such as `/wp find`, `/wp here` and `/wp share`.

## How do map pins and integrations work?

The arrow can follow the game's own map pin and pin links clicked in chat. Check **Follow the game's map pins** in the options. Other addons can send waypoints through the supported waypoint API when **Let other addons set waypoints** is enabled. Sharing a chat pin works for recipients without this addon.

## How do I update without losing discoveries?

Update both addon folders from the same release. Keep your `WTF` folder and SavedVariables. Before a manual backup, close the game and copy `WTF/Account/<account>/SavedVariables/WaypointTracker.lua`. That file also contains settings, so review it before attaching it publicly.

## Report a reproducible problem

[Open a GitHub issue](https://github.com/sanjaygbhat/wowforever-waypoint-tracker/issues) with your addon version, client build, steps, expected result and what happened. Include the error text or a useful screenshot. Remove personal details from attachments. For a wrong location, include the zone and coordinates or use the discovery-sharing form.