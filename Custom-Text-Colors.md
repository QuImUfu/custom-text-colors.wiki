About this mod
----
Custom Text Colors is a mod that should allow ressourcepacks to change the color of texts previously hardcoded. It is intended as a complementary mod to OptiFine.  
It was created because i wanted to change the textures of the enchantment table gui, but it clashed with the text and became unreadable.

If a text can have a different background it should be individually configurable. For obvious reasons texts on the same background that have different colors in vanilla should be as well.

There are more different text-types then required by those requirements, because it was convenient to add them and they don't hurt anyone :frog:. There are also some you'd normally change together that theoretically could have different backgrounds. Both (the unnecessarily separated and the ones usually changed together) are grouped together under group names but can be specified individually if desired.  

If you find a text in **vanilla** minecraft which color is not set in the resource or the data packs and you can't change with this mod, or you want to edit some text color more precisely, please write an issue. 

Usage
----
The you can create a `colors.json` text file inside the `assets/custom-text-colors` in you resourcepack which overwrites the settings in this mod which should mimic vanilla.  
There colors are defined as json. This is, for example, the color of the enchantment costs in the anvil, in case you can craft the items together:
```json
"AnvilScreen.textColor.positive": {
  "red": 128,
  "green": 255,
  "blue": 32
}
```
Color groups are specified in the same file by using a group name as key.  
 
Some texts in Minecraft change over time or depending on circumstances. Those can be set with a similar syntax:  
Using 24bit RGB color space:  
```json
"InGameHud.textColor.ChangingColor": {
  "colorType": "rgb",
  "colors": [
    {
      "red": 31,
      "green": 31,
      "blue": 255
    },
    {
      "red": 255,
      "green": 31,
      "blue": 255
    },
    {
      "red": 255,
      "green": 31,
      "blue": 31
    },
    {
      "red": 255,
      "green": 255,
      "blue": 31
    },
    {
      "red": 31,
      "green": 255,
      "blue": 31
    },
    {
      "red": 31,
      "green": 255,
      "blue": 255
    },
    {
      "red": 31,
      "green": 31,
      "blue": 255
    }
  ]
}
```
or using HSV color space:
```json
"InGameHud.textColor.ChangingColor": {
  "colorType": "hsv",
  "colors": [
    {
      "hue": 1.2,
      "saturation": 0.7,
      "value": 0.6
    },
    {
      "hue": 0.0,
      "saturation": 0.7,
      "value": 0.6
    }
  ]
}
```
However hsv gets converted to rgb via the vanilla conversation function, which is bugged (i think). Don't use it :frog:.  
These changing colors are then a linear color gradient between the values of the list in order. If you put a single color in this list the changing color will always be that color. 

> ### Warning 
> The changing colors have limited resolution. 
> e.g. they might change depending on a number between 0-20 and never take more than these 21 states, so adding 22 colors will look wrong. 

The editable colors can be seen in `src/main/resources/assets/custom-text-colors/colors.json`, which includes some comments to explain some more... exotic colors.  

A example `colors.json` only changing the color of the inventory and whatever container text everywhere (e.g. when you look in to a crafting table the "Crafting Table" and "Inventory" texts) to black:
```json5
{
  "group.textColor.ingame.guiWindow.inventory.heading": {
    // you can add comments
    "red": 0,
    "green": 0,
    "blue": 0
  },
  /*
  And multi-line 
  comments
  */
  "group.textColor.ingame.guiWindow.default": {
    "red": 0,
    "green": 0,
    // anywhere
    "blue": 0
  }
}
```

Color Groups
---
There are default color groups defined in `src/main/resources/assets/custom-text-colors/color_groups.json`. You can add more yourself by creating a `color_groups.json` file with the same syntax in `assets/custom-text-colors` in you resourcepack.  
These groups are overwritten by entries in `colors.json`. That means: if you change a color that is in a group, the non-grouped entry will "win".  

To see all grouped colors individually see `colors-all-example.json`.  

Config Options
---
The config options available in this mod are mostly there for debugging purposes.  
The `"randomMissingColors"` option gives unspecified colors (i.e. colors i forgot to add to my colors.json) a random color instead of their default color, making them more noticeable in testing.  
The `"eyesoreRandom"` option gives all editable texts a random color every frame. This allows to see missing texts at a single glance because they don't flicker.  
The `"pulsatingRandom"` option changes all colors in a smooth gradient between random colors every "pulseSpeedMs" milliseconds. This was added cause IMO it looks fancy :D.  
The `"groupedRandom"` gives every color group and color not in a group a fixed random value. These values are recalculated at restart or when changing the option ingame (e.g. via the Mod Menu mod). This was added for a showcase video i might eventually create :frog:.  