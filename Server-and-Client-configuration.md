The configuration files for Ping Wheel can be found in the Minecraft instance inside the config directory:
```
Example Minecraft Instance/
├─ config/
│  ├─ pingwheel.json
│  ├─ pingwheel.server.json
```
:warning: **NOTE**: these files are only loaded on startup, so it is advised to change them while the game is not running.

## Server

The server can be configured through the config file, or by operators using the `/pingwheel:server` command.
```json
{
  "defaultChannelMode": "AUTO",
  "playerTrackingEnabled": true,
  "msToRegenerate": 1000,
  "rateLimit": 5
}
```
Breakdown of the server config values:
- `defaultChannelMode`: Modifies the behavior of the default channel. When the default channel can't be used, a warning is displayed in a players chat along with instructions on how to switch channels.
  - `AUTO`: Acts similar to the global channel, but players who use a team only send and receive to and from their team members.
  - `DISABLED`: The default channel is disabled, forcing players to switch to their own channels.
  - `GLOBAL`: Disregarding the teams, the default channel always broadcasts to all players in the default channel.
  - `TEAM_ONLY`: Players have to join a team in order to send pings.
- `playerTrackingEnabled`: When pinging a player, the default behavior is the same as with any other entity, where the ping sticks to the target. When set to `false`, the server will prevent players from being trackable with the ping mechanic.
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
  "playerInfoMode": "HOLD",
  "teamColorMode": "FULL",
  "pingSize": 100,
  "channel": "",
  "serverChannels": {
    "localhost": ""
  },
  "removeRadius": 10,
  "raycastDistance": 1024,
  "safeZoneLeft": 5,
  "safeZoneRight": 5,
  "safeZoneTop": 5,
  "safeZoneBottom": 60
}
```
In case you need to change them, here is a breakdown of the hidden entries:
- `removeRadius`: When using the ping hotkey while aiming at an existing ping, this radius (in Minecraft pixels) is used to determine if your cursor is in range to remove it (disabled until a ping exists longer than `correctionPeriod`).
- `raycastDistance`: The maximum range (in blocks) that is passed to the games raycasting algorithm. A known incompatibility with Immersive Portals can be fixed by decreasing this value to 255 (or 511 in newer versions).
- `safeZone*`: The directional indicators leave a gap to the screen edge to respect the pre-defined boundaries. The values are in scaled minecraft pixel format and adhere to the GUI scaling.
