# Noise Modifiers
Noise modifiers are functions that change the shape of the land itself, instead of adding extra features like post processors do. Three of them are enabled by default, but you can enable the rest in the config. Here's a list:
## Peaks
![](https://cdn.discordapp.com/attachments/651608896909213736/652753695586648097/2019-12-07_19.09.42.png)
*But do they have snowier snow?*
#### Config name: `"PEAKS"`
#### Since: 0.5.0
#### Enabled by default: true
#### Author: Valoeghese
Peaks noise creates large mountains independent of the rest of the terrain, creating quite a bit of variability in the terrain. In 0.4.X versions they were part of the base terrain generator, but have been moved to a Noise Modifier as of 0.5.0.

## Mesas
![](https://cdn.discordapp.com/attachments/651608793880461322/657932690456182785/unknown.png)
*This is a mesa mesa.*
#### Config name: `"MESA"`
#### Since: 0.5.0
#### Enabled by default: true
#### Author: Valoeghese
Mesas (not to be confused with the biome) are raised areas of land that occur in flat areas. Their height is random.

## Domes
![](https://cdn.discordapp.com/attachments/651608793880461322/658196554905288732/unknown.png)
*They're also known as ~~depression~~ depressions.*
#### Config name: `"DOMES"`
#### Since: 0.5.0
#### Enabled by default: true
#### Author: SuperCoder79
Domes are areas of land that are lower than the surrounding areas. They make the terrain more variable and interesting.

## Sandbars
![](https://cdn.discordapp.com/attachments/651608896909213736/657762625207402516/unknown.png)
*Aren't sandbars supposed to be underwater?*
#### Config name: `"SANDBARS"`
#### Since: 0.5.0
#### Enabled by default: false
#### Author: SuperCoder79
Sandbars are features off the coast that jut up, as the waves wash sand together. They can be variable in size, and most are underwater.

## Fjords
![](https://cdn.discordapp.com/attachments/651608067837919262/658433418371006533/unknown.png)
*rivers++*
#### Config name: `"FJORDS"`
#### Since: 0.5.0
#### Enabled by default: false
#### Author: SuperCoder79
Fjords are inlets of water. They carve through the rest of the terrain, creating a large, bendy river.

## "Volcanic" Vents
![](https://cdn.discordapp.com/attachments/651607986661228599/658428213172764677/unknown.png)
*"Volcanic" means lava, right?*
#### Config name: `"VENTS"`
#### Since: 0.5.0
#### Enabled by default: false
#### Author: SuperCoder79
These highly cursed vents are the remnants of old volcanoes: or at least, that's my justification for creating this horrible mess. The outside is a large ridge, and the inside is much lower than the surrounding terrain. They are pretty big and spread apart.
