[Home](https://github.com/sanjaygbhat/wowforever-waypoint-tracker/wiki) · [Install & quick start](https://github.com/sanjaygbhat/wowforever-waypoint-tracker/wiki/Installation-and-Quick-Start) · [Commands & options](https://github.com/sanjaygbhat/wowforever-waypoint-tracker/wiki/Commands-and-Options) · [Troubleshooting](https://github.com/sanjaygbhat/wowforever-waypoint-tracker/wiki/Troubleshooting-and-Compatibility) · [Discoveries & privacy](https://github.com/sanjaygbhat/wowforever-waypoint-tracker/wiki/Discoveries-Privacy-and-Contributing)

# Commands & Options

## Everyday commands

| Command | Action |
|---|---|
| `/wp` | Open or close the window |
| `/way 42 65` | Set a waypoint in your current zone |
| `/way Westfall 56 47 Sentinel Hill` | Set a named waypoint in another zone |
| `/way hogger` | Go to a unique exact-name match, or open Find with that search |
| `/wp find [name]` | Open Find and optionally search |
| `/wp here [name]` | Mark where you stand |
| `/wp share` | Prepare your current location in chat |
| `/wp share Westfall 56 47 [name]` | Prepare a spot in chat without setting a waypoint |
| `/wp list` | List waypoints and distances |
| `/wp closest` | Select the closest waypoint |
| `/wp clear` | Remove the current waypoint |
| `/wp clear all` | Remove all waypoints |
| `/wp arrow` | Show or hide the arrow |
| `/wp help` | Show the command list in game |

Zone names follow your game client's language. Partial zone names work. If another addon has registered `/way`, use Waypoint Tracker's window and `/wp` commands.

## Move and resize the arrow

Open **Esc → Edit Mode**, select the arrow's blue box, and drag or resize it. Each Edit Mode layout keeps its own placement. You can also use **Move Arrow** in `/wp`. **Reset** restores the arrow's default position, size and visibility.

The text has its own size and visibility settings. Enable **Move the text separately** to position it independently. The arrow does not catch mouse clicks during normal play.

![The window and options panel](https://raw.githubusercontent.com/sanjaygbhat/wowforever-waypoint-tracker/main/docs/screenshots/03-window.jpg)

## Choose the settings you need

The basic window has arrow visibility, size, movement and reset. **Show more options** opens the rest:

| Area | Useful controls |
|---|---|
| Arrow | Distance-based colours, facing-based colours or one colour; fading; hide in combat or on flight paths |
| Text | Name, distance and time-to-arrive; size, visibility and independent placement |
| Arrival | Arrival distance, sound, removal and selecting the next closest waypoint |
| Maps | World-map/minimap pins, map coordinates, Ctrl + Right-click and following the game's map pins |
| General | Corpse direction, closest waypoint, remembered waypoints, metres, minimap button and integrations |
| Learning | Turn local discovery learning on or off |

**Reset All Settings** restores settings while keeping your waypoints. Options also appear under **Options → AddOns → Waypoint Tracker**. In **Key Bindings → AddOns**, bind actions such as opening Find or sharing your location.

The addon follows your client language automatically: English, German, French, Spanish, Portuguese, Russian, Korean, Simplified Chinese or Traditional Chinese.