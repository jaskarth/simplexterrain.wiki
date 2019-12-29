# Config Documentation
Here you can find what all the config values represent. Numbers that don't have decimal points here only support integers!
If you don't want to change all the values yourself, try some [config presets!](https://github.com/SuperCoder7979/simplexterrain/wiki/Config-Presets)

# Table of contents
1. [General Configs](https://github.com/SuperCoder7979/simplexterrain/wiki/Config-Documentation#general-configs)
2. [Terrain Configs](https://github.com/SuperCoder7979/simplexterrain/wiki/Config-Documentation#terrain-configs)
3. [Biome Configs](https://github.com/SuperCoder7979/simplexterrain/wiki/Config-Documentation#biome-configs)
4. [Temperature and Humidity Configs](https://github.com/SuperCoder7979/simplexterrain/wiki/Config-Documentation#temperature-and-humidity-control-for-biomes)




# General configs
## configVersion
#### Default value: Whatever version the mod is at
Simplex Terrain Generation uses this value to figure out when to update the config with new values. Don't change it!

## doModCompat
#### Default value: `true`
Whether to do mod compat with Winter Biomes Mod, Traverse, and Terrestria.

## addDetailNoise
#### Default value: `true`
Whether to add more detail to the landscape or not. This decreases performance *very* slightly.

## reloadConfigCommand
#### Default value: `false`
Enables a method to reload the config from disk. NOTE: this doesn't work with threaded noise generation!!!! It will crash and you will be sad.

## optimizeChunkGenerationInvasively
#### Default value: `true`
Uses mixins to `PalettedContainer` and `ChunkSection` to get rid of code that slows down the placement of blocks. WARNING: This removes `PalettedContainer`'s thread safety! If you notice mod misbehavior, try turning this off.

## threadedNoiseGeneration
#### Default value: `true`
Whether to allow the use of multiple threads to generate noise, speeding up terrain generation considerably.

## noiseGenerationThreads
#### Default value: `2`
How many threads to use for noise generation if `threadedNoiseGeneration` is enabled. You should set this to the amount of *physical cores* (not logical cores!) in your computer. If you set this too high, your world generation will actually slow down! **NOTE: This value must be a power of two!**

## simplexIsDefault
#### Default value: `false`
Setting this to true will put the Simplex Terrain in the world generation options as the default, shifting everything by one. Useful for debugging or modpack makers, or for people who enjoy Simplex Terrain ;)



# Terrain configs

## noiseGenerator
#### Default value: `SIMPLEX`
Changes between the 5 implemented noise generators. For more information [visit the Noise Implementations page.](https://github.com/SuperCoder7979/simplexterrain/wiki/Noise-Implementations)

## postProcessors
#### Default value: `[]`
Adds post processors for modifying the terrain after it's been generated. Currently there are only a couple, as this feature is still in development. Head over to the [Post processors](https://github.com/SuperCoder7979/simplexterrain/wiki/Post-Processors) page for more information.

## terrainModifiers
#### Default value: `["PEAKS", "MESA", "DOMES"]`
Adds noise modifiers that change the shape of the terrain. They make the terrain more variable and interesting to visit. Check out the [Noise Modifiers](https://github.com/SuperCoder7979/simplexterrain/wiki/Noise-Modifiers) page for more information.

## baseHeight
#### Default value: `100`
The default elevation. Increasing this will shift the terrain up, and vice versa.

## seaLevel
#### Default value: `63`
The default height of the ocean. Beaches generate between this height and the lowland starting height. At half of this height, deep ocean will spawn.

## baseOctaveAmount
#### Default value: `11`
How many octaves the base height terrain will generate. Each octave makes the terrain generation more hilly. With 12 octaves, you will have hills of 2x the height and 2x the size compared to 11 octaves. We have a function which ensures that the height does not go over y255, unless you decide to use 100 octaves or something 😄 Remember, each octave is it's own noise function and thus takes time to calculate!

## detailOctaveAmount
#### Default value: `2`
How many octaves the detail generator has. Adding more here will make more areas of the land "messy", and will make the messy areas more messy, so to speak.

## scaleOctaveAmount
#### Default value: `2`
How many octaves the scale factor generator has. Increasing or decreasing this value will make the land more or less hilly, respectively.

## peaksOctaveAmount
#### Default value: `2`
How many octaves of extra mountain noise to generate. Setting this to 0 eliminates extra mountain noise, and setting it higher will make extra mountains taller and bigger.

## baseNoiseFrequencyCoefficient
#### Default value: `0.75`
How spread apart mountain peaks are, and how flat the land is. Increasing this value will flatten the land and spread apart mountains. NOTE: This does not effect the Peaks noise modifier!

## baseNoiseSamplingFrequency
#### Default value: `1.0`
Increases the sampling frequency. Changing this has the same effect as changing the value above.

## detailAmplitudeHigh
#### Default value: `2.0`
How high the detail noise will generate. Increasing this will make detail noise more "messy".

## detailAmplitudeLow
#### Default value: `4.0`
How low the detail noise will generate. This value is negated.

## detailFrequency
#### Default value: `20.0`
How clustered the detail noise will be.

## scaleAmplitudeHigh
#### Default value: `0.2`
The maximum scale factor. Increasing this will make mountains jut up more, and reduce flat land. Decreasing this will make land changes more gradual. `0.2` is a nice balance so some areas increase in elevation greatly while others are flatter.

## scaleAmplitudeLow
#### Default value: `0.09`
The minimum scale factor. This value is negated before it is used. Changing this has the same effect as the option above.

## scaleFrequencyExponent
#### Default value: `10.0`
How clustered high scale areas (high elevation) will be. This value is raised to the power of 2 (2^value). Setting this high will increase the distance between areas with high elevation changes.

## detailNoiseThreshold
#### Default value: `0.0`
Detail noise will only generate when it's noise above this value. Setting it to 0.0 makes it so detail noise can only increase the terrain, not decrease it.

## scaleNoiseThreshold
#### Default value: `-0.02`
Detail noise will only generate when the scale noise is above this value.

## peaksFrequency
#### Default value: `750.0`
How clustered the Peaks noise modifier noise will be. Increasing this will increase the distance between which the Peaks noise modifier adds to the land and make the mountains flatter.

## peaksSampleOffset
#### Default value: `-0.33`
The threshold for the Peaks noise modifier to generate. Setting this higher will increase the amount of

## peaksAmplitude
#### Default value: `280.0`
How high up the extra mountain noise will generate.



# Biome configs

## lowlandStartHeight
#### Default value: `68`
The y value when the lowlands biome area starts.

## midlandStartHeight
#### Default value: `90`
The y value when the midlands biome area starts.

## highlandStartHeight
#### Default value: `140`
The y value when the highlands biome area starts.

## toplandStartHeight
#### Default value: `190`
The y value when the mountain peaks biome area starts.

## biomeScaleAmount
#### Default value: `8`
Larger values make the biomes bigger while smaller numbers shrink the biome size.



# Temperature and humidity control for biomes

## temperatureOctaveAmount
#### Default value: `1`
Controls the amount of octaves of noise used in temperature calculation.

## humidityOctaveAmount
#### Default value: `2`
Controls the amount of octaves used in humidity calculation.

## temperatureFrequency
#### Default value: `15.0`
How spread out temperature changes are. Increasing this value will increase the temperature changes, making it more gradual.

## humidityFrequency
#### Default value: `11.0`
Does the same thing as the option above but modifies the humidity.

## temperatureAmplitude
#### Default value: `1.2`
The minimum and maximum temperature. If you set this lower, the entire world will be temperate without any major temperature changes. Setting it higher will increase the occurrences of temperature extremes.

## humidityAmplitude
#### Default value: `1.2`
Does the same thing as the option above but with humidity.



# Noise Modifier configs
Noise modifier configs all have a version on them. As with the main config, don't change this!

# Peaks Noise Modifier
#### File: `config/simplexterrain/noisemodifiers/peaks.json`
## comment
#### Default value: `"The config for the peaks noise modifier remains in the main config for compatibility reasons."`
Self explanatory :)

# Mesa Noise Modifier


# Fjord Noise Modifier
#### File: `config/simplexterrain/noisemodifiers/fjords.json`

## scale
#### Default value: `980`
Determines how far apart and large the fjords are. Increasing this will make them larger, and vice versa

## threshold
#### Default value: `0.13`
Determines how far apart the fjords are. Increasing this value will make them closer together. Increasing this value too much will make them into small circles, so be careful!

## size
#### Default value: `0.04`
Controls the size of the fjords. Increasing it will make them bigger and the generated land a bit taller. Decreasing it will make small

## depthModifier
#### Default value: `500.0`
This value controls the depth of the fjord. Increasing it will make the fjord bigger, and vice versa.

# Domes Noise Modifier
#### File: `config/simplexterrain/noisemodifiers/domes.json`

## octaves
#### Default value: `3`
The amount of octaves the noise generator uses.

## frequency
#### Default value: `200.0`
How spread apart the domes/depressions in the terrain are. Increasing this value will spread it apart more, while making the areas bigger.

## blocksReplaceAmt
#### Default value: `40.0`
How deep the domes/depressions are. Increasing this will make them deeper and vice versa.

## replaceThreshold
#### Default value: `0.0`
How many domes/depressions to put onto the terrain. Increasing this value will decrease the amount of domes/depressions while decreasing it will increase the amount.