# Config Documentation
Here you can find what all the config values represent. Numbers that don't have decimal points here only support integers!
If you don't want to change all the values yourself, try some [config presets!](https://github.com/SuperCoder7979/simplexterrain/wiki/Config-Presets)

## configVersion
#### Default Value: Whatever version the mod is at
Simplex Terrain Generation uses this value to figure out when to update the config with new values. Don't change it!

## doModCompat
#### Default Value: `true`
Whether to do mod compat with Winter Biomes and Traverse or not.

## addDetailNoise
#### Default Value: `true`
Whether to add more detail to the landscape or not. This decreases performance *very* slightly.

## sacrificeAccuracyForSpeed
#### Default Value: `true`
Whether to use a much faster but far less accurate square root function for the sake of speed. There is not much difference between this and the regular root function. It only affects Worley Noise.

# Terrain configs

## noiseGenerator
#### Default value: `SIMPLEX`
Changes between the 5 implemented noise generators. For more information [click here.](https://github.com/SuperCoder7979/simplexterrain/wiki/Noise-Implementations)

## baseHeight
#### Default value: `100`
The default elevation. Increasing this will shift the terrain up, and vice versa.

## baseOctaveAmount
#### Default value: `11`
How many octaves the base height generator has.

## detailOctaveAmount
#### Default value: `2`
How many octaves the detail generator has.

## scaleOctaveAmount
#### Default value: `2`
How many octaves the scale factor generator has.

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
The minimum scale factor. This value is negated.

## scaleFrequencyExponent
#### Default value: `10.0`
How clustered high scale areas (high elevation) will be. This value is raised to the power of 2 (2^value).

## detailNoiseThreshold
#### Default value: `0.0`
Detail noise will only generate when above this value.

## scaleNoiseThreshold
#### Default value: `-0.02`
Detail noise will only generate when the scale noise is above this value.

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
