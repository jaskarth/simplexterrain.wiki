# Config Presets
Here you can find some working presets for noise implementations that don't work normally (I'm looking at you, worley noise.) You only need to change the values listed here, you can keep everything else the same.

## Actually working Worley noise
![](https://cdn.discordapp.com/attachments/546812532070023186/652303110051594250/unknown.png)
```
"sacrificeAccuracyForSpeed": true,
"noiseGenerator": "WORLEY",
"baseHeight": 40,
"baseOctaveAmount": 10,
"baseNoiseFrequencyCoefficient": 0.55
```
*Note: if you would like Worley noise to look more "right", you can disable `sacrificeAccuracyForSpeed` but from testing it doesn't have a huge impact on worldgen.*

## Actually working Cubic noise
![](https://cdn.discordapp.com/attachments/651607986661228599/652270019014819850/unknown.png)
```
"noiseGenerator": "CUBIC",
"baseOctaveAmount": 10,
"baseNoiseFrequencyCoefficient": 0.55
```

## Actually working Value noise
![](https://cdn.discordapp.com/attachments/651608793880461322/652674253937967134/unknown.png)
```
"noiseGenerator": "VALUE"
"baseOctaveAmount": 10,
"baseNoiseFrequencyCoefficient": 1.0
```

## Hyper Flat
![](https://cdn.discordapp.com/attachments/651608793880461322/652327104075268116/unknown.png)
*I am become RTG 2, flattener of worlds*
```
"noiseGenerator": "CUBIC",
"baseOctaveAmount": 10,
"baseNoiseFrequencyCoefficient": 1.25,
"scaleFrequencyExponent": 40.0
```

## Foothills
![](https://cdn.discordapp.com/attachments/651608793880461322/652333136335732756/unknown.png)
*Generates large hills very frequently*
```
"baseOctaveAmount": 10,
"baseNoiseFrequencyCoefficient": 0.15,
"scaleAmplitudeHigh": 0.07,
"scaleAmplitudeLow": 0.03
```

##Archipelago
![](https://cdn.discordapp.com/attachments/651608067837919262/655630933478735882/unknown.png)
*Generates large islands in vast amounts of shallow ocean. NOTE: This preset doesn't work with Simplex Caves!*
```
"baseHeight": 50,
"baseOctaveAmount": 6,
"peaksOctaveAmount": 1,
"peaksFrequency": 700.0,
"baseNoiseFrequencyCoefficient": 0.45,
"lowlandStartHeight": 65,
"biomeScaleAmount": 8
```

## Massive Archipelago
![](https://cdn.discordapp.com/attachments/593962640607412252/658268848356589578/2019-12-22_07.22.10.png)
*Generates massive islands with deep oceans! It's much more expansive than the regular archipelago.*
#### Thank you Altimus for contributing this preset!
```
"noiseGenerator": "CUBIC",
"baseHeight": 40,
"baseOctaveAmount": 6,
"peaksOctaveAmount": 1,
"baseNoiseFrequencyCoefficient": 1.25,
"baseNoiseSamplingFrequency": 2.0,
"detailFrequency": 25.0,
"scaleFrequencyExponent": 40.0,
"peaksFrequency": 700.0,
"peaksSampleOffset": -0.13,
"peaksAmplitude": 177.0,
"lowlandStartHeight": 66,
"midlandStartHeight": 70,
"highlandStartHeight": 165,
"toplandStartHeight": 170,
"biomeScaleAmount": 9
```

### Want to contribute your own?
If you want to add your own preset on here, ping SuperCoder79#3673 on our [Discord server](https://discord.gg/BuBGds9) with the edited lines in the config and a screenshot showing the change, and we will add it to this list, crediting you.