I got led into this puzzle by my hangar system as I needed to save the custom data of the ship as well as the ship itself. After a long while of trying to figure it out I actually found this [post on reddit](https://www.reddit.com/r/NoMansSkyMods/comments/dkob5c/manual_ship_and_multitool_color_customization/) going over it in more detail. (It later got pointed out to me that there is also this more detailed information available on [StepModifications](https://stepmodifications.org/wiki/NoMansSky:Reference_Guides/TEXTURES/Ship_Coloring) )

For the sake of conserving this information, and to explain to my future self how this works, I’ll quickly go over the process on this page.

The process can be repeated by using an editor such as the one by [goatfungus](https://github.com/goatfungus/NMSSaveEditor) or [NomNom](https://github.com/zencq/NomNom).

## Ship Index
The first step is to figure out on which index the ship is that you wish to change the colour on. <br>
When viewing your save-file navigate to **PlayerStateData** and look for **ShipOwnership**.<br>
This list should contain all the ship your character has.<br>
(I highly suggest giving your ship a custom name in game to more easily find it in the list as custom names are actually saved.)<br>
If your ship is the first one in the array then we know its index is 0. Since you can have up to 12 ships the index will go up to 11.<br>


## Finding the correct CharacterCustomisationData
Once you know the right index you’ll have to navigate to PlayerStateData and look for CharacterCustomisationData.<br>
This should be an array of a fixed length of 23 objects that each points to different aspects of your character.

| Index         | Data          |
| ------------- | ------------- |
| 0             | Character     |
| 1             | Roamer        |
| 2             | Multitool     |
| 3             | Ship index 0  |
| 4             | Ship index 1  |
| 5             | Ship index 2  |
| 6             | Ship index 3  |
| 7             | Ship index 4  |
| 8             | Ship index 5  |
| 9             | Nomad         |
| 10            | Colossus      |
| 11            | Pilgrim       |
| 12            | (unused)      |
| 13            | Nautilon      |
| 14            | Minotaur      |
| 15            | Freighter     |
| 16            | (unused)      |
| 17            | Ship index 6  |
| 18            | Ship index 7  |
| 19            | Ship index 8  |
| 20            | Ship index 9  |
| 21            | Ship index 10 |
| 22            | Ship index 11 |

This means that if the ship you want to edit is on the 6th index of the **ShipOwnership** array, you’ll want to edit the object at index 17 in the **CharacterCustomisationData** array.

## Editing the data
Make sure that you edit the object and not insert/delete one. The index of the array has to be of length 23.
The object, if there are no custom colours applied should look like this:
``` json
{
  "SelectedPreset": "^",
  "CustomData": {
    "DescriptorGroups": [],
    "Colours": [],
    "TextureOptions": [],
    "BoneScales": [],
    "Scale": 1
  }
}

```
In order to set the custom colours of the ship you’ll have to add certain palettes to the Colours array.
The palettes needed depend on what kind of ship you wish to colour.
The following examples will set the ship colours to white.

<details  >
<summary>  Normal ship  </summary>

``` json
"Colours":[
      {
        "Palette":{
          "Palette":"Paint",
          "ColourAlt":"Primary"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      },
      {
        "Palette":{
          "Palette":"Paint",
          "ColourAlt":"Alternative3"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      },
      {
        "Palette":{
          "Palette":"Paint",
          "ColourAlt":"Alternative2"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      },
      {
        "Palette":{
          "Palette":"Paint",
          "ColourAlt":"Alternative1"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      },
      {
        "Palette":{
          "Palette":"Custom_Torso",
          "ColourAlt":"Primary"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      }
    ]

```

</details> 

<details  >
<summary>  Solar sail  </summary>

``` json
   "Colours":[
      {
        "Palette":{
          "Palette":"Paint",
          "ColourAlt":"Primary"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      },
      {
        "Palette":{
          "Palette":"Custom_Torso",
          "ColourAlt":"Alternative1"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      },
      {
        "Palette":{
          "Palette":"Paint",
          "ColourAlt":"Alternative3"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      },
      {
        "Palette":{
          "Palette":"Custom_Torso",
          "ColourAlt":"Primary"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      },
      {
        "Palette":{
          "Palette":"SailShip_Sails",
          "ColourAlt":"Primary"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      }
    ]

```

</details> 

<details  >
<summary> Sentinel Ship: (Note that only the first two will take effect due to how the seed affects the colours of this ship)  </summary>

``` json
 "Colours":[
      {
        "Palette":{
          "Palette":"Paint",
          "ColourAlt":"Primary"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      },
      {
        "Palette":{
          "Palette":"Paint",
          "ColourAlt":"Alternative1"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      },
      {
        "Palette":{
          "Palette":"Paint",
          "ColourAlt":"Alternative2"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      },
      {
        "Palette":{
          "Palette":"Paint",
          "ColourAlt":"Alternative3"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      },
      {
        "Palette":{
          "Palette":"Custom_Torso",
          "ColourAlt":"Primary"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      }
    ]


```

</details> 

<details  >
<summary> Living Ship </summary>

``` json
 "Colours":[
      {
        "Palette":{
          "Palette":"Rock",
          "ColourAlt":"Primary"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      },
      {
        "Palette":{
          "Palette":"Scale",
          "ColourAlt":"Primary"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      },
      {
        "Palette":{
          "Palette":"BioShip_Body",
          "ColourAlt":"Primary"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      },
      {
        "Palette":{
          "Palette":"BioShip_Underbelly",
          "ColourAlt":"Primary"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      },
      {
        "Palette":{
          "Palette":"BioShip_Cockpit",
          "ColourAlt":"Primary"
        },
        "Colour":[1.0, 1.0, 1.0, 1.0]
      }
    ]


```

</details> 

## Changing Colours
Next up is changing the actual colours of the 5 parts of your ship.<br>
The Colour field is an array containing the following values: [ red , green , blue , alpha ]. <br>
These values range from 0-1 and the alpha value is better left untouched as it has no real effect.<br>
Colours are commonly noted down as rgb values that range from 0-255. So if you have a value you’ll have to divide it 255 to map it to the range that we need.<br>
Here are some common examples of colours:

| Colour        | RGB               | Data                 |
| ------------- | ----------------- | -------------------- |
| Black         | rgb(0,0,0)        | [0.0, 0.0, 0.0, 1.0] |
| White         | rgb(255,255,255)  | [1.0, 1.0, 1.0, 1.0] |
| Grey          | rgb(125,125,125)  | [0.5, 0.5, 0.5, 1.0] |
| Red           | rgb(255,0,0)      | [1.0, 0.0, 0.0, 1.0] |
| Orange        | rgb(255,125,0)    | [1.0, 0.5, 0.0, 1.0] |
| Yellow        | rgb(255,125,0)    | [1.0, 1.0, 0.0, 1.0] |
| Green         | rgb(0,255,0)      | [0.0, 1.0, 0.0, 1.0] |
| Cyan          | rgb(0,255,255)    | [0.0, 1.0, 1.0, 1.0] |
| Blue          | rgb(0,0,255)      | [0.0, 0.0, 1.0, 1.0] |
| Violet        | rgb(125,0,255)    | [0.5, 0.0, 1.0, 1.0] |
| Magenta       | rgb(255,0,255)    | [1.0, 0.0, 1.0, 1.0] |

Once you’ve chosen the colours you need, save your changes and test out if it worked.

If you need more information about this process don't hesitate to ask the experts over in the [No Man's Sky Creative & Sharing Hub](https://discord.gg/QMCTefAD2p).
There you will also find a service that will do this whole process for you automatically.

