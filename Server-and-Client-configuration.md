The configuration files for Ping Wheel can be found in the Minecraft instance inside the config directory:
```
Example Minecraft Instance/
├─ config/
│  ├─ ping-wheel.json
│  ├─ ping-wheel.server.json
```
:warning: **NOTE**: these files are only loaded on startup, so it is advised to change them while the game is not running.

## Server

As of version 1.8 of Ping Wheel, the server can be configured through the following config file:
```json
{
  "globalChannelDisabled": false,
  "msToRegenerate": 1000,
  "rateLimit": 5
}
```
Breakdown of the server config values:
- `globalChannelDisabled`: When true, the global channel can not be used by players. Attempting to do so displays a warning in their chat along with instructions on how to switch channels.
- `msToRegenerate`: The duration in milliseconds before regenerating a ping usage.
- `rateLimit`: The number of pings a player can send in a "burst" before waiting for the regeneration. Setting this to `1` results in a regular cooldown. The value `0` is used to disable the rate limit altogether.

## Client

Adjusting the Client configuration can mostly be achieved through the menu that is available in-game.  
The menu can be opened with one of the following options:
- by using the `/pingwheel config` command
- via the hotkey (not set by default)
- through the Mod Menu (Fabric) & Mod Browser (Forge)

Some options are hidden from the settings screen, since they only have to be changed rarely.  
The client config looks like this:
```json
{
  "pingVolume": 100,
  "pingDuration": 7,
  "pingDistance": 2048,
  "correctionPeriod": 1.0,
  "itemIconVisible": true,
  "directionIndicatorVisible": true,
  "nameLabelForced": false,
  "pingSize": 100,
  "channel": "",
  "raycastDistance": 1024,
  "safeZoneLeft": 5,
  "safeZoneRight": 5,
  "safeZoneTop": 5,
  "safeZoneBottom": 60
}
```
In case you are encountering compatibility issues, here is a breakdown of the hidden entries:
- `raycastDistance`: The maximum range (in blocks) that is passed to the games raycasting algorithm. A known incompatibility with Immersive Portals can be fixed by decreasing this value to 255 (or 511 in newer versions).
- `safeZone*`: The directional indicators leave a gap to the screen edge to respect the pre-defined boundaries. The values are in scaled minecraft pixel format and adhere to the GUI scaling.
