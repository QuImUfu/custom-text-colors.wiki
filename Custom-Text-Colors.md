About this mod
----
Custom Text Colors is a mod that should allow ressourcepacks to change the color of texts previously hardcoded. It is intended as a complementary mod to OptiFine.  
It was originally created because i wanted to change the textures of the enchantment table gui, but it clashed with the text and became unreadable.

This mod should allow every single text to be edited separately that either:
 - has a different color in vanilla
 - can have a different background (with OptiFine)

There are more different text-types then required by those, because it was convenient to add them (because i needed to reference those on multiple places anyway). Those should be grouped together in src/main/resources/assets/custom-text-colors/color_groups.json .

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
however hsv gets converted to rgb via the vanilla conversation function, which is bugged (i think). Don't use it :frog:.  
The editable colors can be seen in src/main/resources/assets/custom-text-colors/colors.json, which includes some comments to explain some more... exotic colors.
To see all grouped colors individually see colors-all-example.json  

A example colors.json only changing the color of the inventory and whatever container text everywhere (e.g. when you look in to a crafting table the "Crafting Table" and "Inventory" texts) to black:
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
  },
}
```