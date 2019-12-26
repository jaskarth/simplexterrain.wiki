# Config Documentation
Here you can find what all the config values represent. Numbers that don't have decimal points here only support integers!
If you don't want to change all the values yourself, try some [config presets!](https://github.com/SuperCoder7979/simplexterrain/wiki/Config-Presets)

## configVersion
#### Default value: Whatever version the mod is at
Simplex Terrain Generation uses this value to figure out when to update the config with new values. Don't change it!

## doModCompat
#### Default value: `true`
Whether to do mod compat with Winter Biomes and Traverse or not.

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

# Terrain configs

## noiseGenerator
#### Default value: `SIMPLEX`
Changes between the 5 implemented noise generators. For more information [click here.](https://github.com/SuperCoder7979/simplexterrain/wiki/Noise-Implementations)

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
How many octaves the base height generator has.

## detailOctaveAmount
#### Default value: `2`
How many octaves the detail generator has.

## scaleOctaveAmount
#### Default value: `2`
How many octaves the scale factor generator has.

## peaksOctaveAmount
#### Default value: `2`
How many octaves of extra mountain noise to generate. Setting this to 0 eliminates extra mountain noise.

## baseNoiseFrequencyCoefficient
#### Default value: `0.75`
How spread apart mountain peaks are, and how flat the land is.

## baseNoiseSamplingFrequency
#### Default value: `1.0`
This does.... something

## detailAmplitudeHigh
#### Default value: `2.0`
How high the detail noise will generate.

## detailAmplitudeLow
#### Default value: `4.0`
How low the detail noise will generate. This value is negated.

## detailFrequency
#### Default value: `20.0`
How clustered the detail noise will be.

## scaleAmplitudeHigh
#### Default value: `0.2`
The maximum scale factor.

## scaleAmplitudeLow
#### Default value: `0.09`
The minimum scale factor. This value is negated before it is used.

## scaleFrequencyExponent
#### Default value: `10.0`
How clustered high scale areas (high elevation) will be. This value is raised to the power of 2 (2^value).

## detailNoiseThreshold
#### Default value: `0.0`
Detail noise will only generate when above this value.

## scaleNoiseThreshold
#### Default value: `-0.02`
Detail noise will only generate when the scale noise is above this value.

## peaksFrequency
#### Default value: `750.0`
How clustered the extra mountain noise will be.

## peaksSampleOffset
#### Default value: `-0.33`
The threshold for extra mountains to generate.

## peaksAmplitude
#### Default value: `280.0`
How high up the extra mountain noise will generate.

# Biome configs

## lowlandStartHeight
#### Default value: `68`
The y value when low lands start.

## midlandStartHeight
#### Default value: `90`
The y value when forested areas start.

## highlandStartHeight
#### Default value: `140`
The y value when subalpine taigas start.

## toplandStartHeight
#### Default value: `190`
The y value when mountain peaks start.

## biomeScaleAmount
#### Default value: `7`
Larger values make the biomes bigger while smaller numbers shrink them.

# Temperature and humidity control for biomes

## temperatureOctaveAmount
#### Default value: `1`

## humidityOctaveAmount
#### Default value: `2`

## temperatureFrequency
#### Default value: `15.0`

## humidityFrequency
#### Default value: `11.0`

## temperatureAmplitude
#### Default value: `1.2`

## humidityAmplitude
#### Default value: `1.2`

