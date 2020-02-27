# Post Processors
Post processors are a way that you can add optional features to your terrain generation. They are in development and are thus disabled by default, but you can enable them in the config. Here's a list:

## Rivers
![](https://cdn.discordapp.com/attachments/523251999899385875/653086568319418369/2019-12-08_17.04.57.png)
*I swear the rivers aren't cursed!* 😳 
#### Config name: `"RIVERS"`
#### Since: 0.4.0
#### Author: Valoeghese
Rivers flow from higher terrain to lower terrain (usually) and ultimately end up at the ocean. There are still a few bugs with them, as you can see in the screenshot. This does not work with noise modifiers!

## Simplex Caves
![](https://cdn.discordapp.com/attachments/523251999899385875/653086482306826272/unknown.png)
*We beat Mojang to the cave update :)*
#### Config name: `"SIMPLEX_CAVES"`
#### Since: 0.4.0
#### Author: SuperCoder79
Simplex caves are large and interconnected. They are mostly finished but require some more testing before they can be added as a default.

## Erosion Simulation
![](https://cdn.discordapp.com/attachments/546812532070023186/655962404982751232/unknown.png)  
*The word "simulation" is used very loosely around here.*
#### Config name: `"EROSION"`
#### Since: 0.4.3
#### Author: SuperCoder79
Takes chunks out of the land in random areas, sometimes exposing stone. It's supposed to represent areas in the world where stone comes out of the ground. NOTE: Grass sometimes spawns in the air in eroded areas, sadly this is a vanilla bug that couldn't be fixed by us (Believe me, we tried *everything*).

## Rock Layers
![](https://cdn.discordapp.com/attachments/651607986661228599/655510716849192960/unknown.png)  
*I would like to thank the 1456 blocks of TNT who valiantly sacrificed themselves for this screenshot.*
#### Config name `"STRATA"`
#### Since: 0.4.3
#### Author: SuperCoder79
Separates the world into distinct rock layers! It may make survival hard, so keep that in mind. This works well with the Erosion post processor.

