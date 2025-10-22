As of version 1.5 of Ping Wheel, the default ping icon can be changed with resource packs.  
To achieve this, your resource pack can provide an image for `pingwheel/textures/ping.png`, which might look like this:
```
Example Resource Pack/
├─ pack.mcmeta
├─ assets/
│  ├─ pingwheel/
│  │  ├─ textures/
│  │  │  ├─ ping.png
```

## Important Notes

* Ping Wheel version 1.5-1.11 use the `ping-wheel` directory, as of Ping Wheel version 1.12, the assets directory is `pingwheel`
* Aspect ratios other than 1:1 (square) will result in a stretched texture
* We recommend using 16x16 textures for least distorted results at distance
* It is best practice to only use the border of your texture for outlines and not for the icon itself

## Example Texture

This is what a custom icon could look like in-game:

![ping_screenshot](https://github.com/LukenSkyne/Minecraft-Ping-Wheel/assets/29918069/5a16acc5-3dad-4f71-9322-48d4cf6c5dc5)

The image we used above can be found here → ![ping](https://github.com/LukenSkyne/Minecraft-Ping-Wheel/assets/29918069/1d4fed02-862e-4c42-b26d-3aea888bacdd) ← (16x16 icon)  
As you can see below, the ping icon does not fill out the whole canvas to allow for an outline:

![ping_example](https://github.com/LukenSkyne/Minecraft-Ping-Wheel/assets/29918069/55909c13-fedd-41f5-8acb-5f78956e7f90)
