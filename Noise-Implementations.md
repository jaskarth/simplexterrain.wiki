Starting with Simplex Terrain Generation 0.3.0, you can choose between 4 different noise implemenations for the terrain generator to use, not just Simplex noise! Here's a list of them and how they generate:

*When we mention a noise algorithm works "out of the box", it means that if you leave all the configs to the default and change just the `noiseGenerator` value it will create a world that is playable.

## Simplex Noise
#### Config option: `SIMPLEX`
#### Speed: Fast (Average 8ms per chunk)
#### Author: Ken Perlin

Simplex noise is the basis behind this mod, hence the name! Before 0.3.0 it was the only noise function available to use. It's been fine tuned to create interesting terrain that is both fun and challenging to play on.

## Perlin Noise
#### Config option: `PERLIN`
#### Speed: Moderate (Average 11ms per chunk)
#### Author: Ken Perlin

The classic noise function! It is very similar to simplex noise, so you may not see much difference. With the default configs, it makes almost identical terrain when compared with Simplex noise. The only difference is that the terrain is less high and a bit flatter. It will work out of the box with the default configs, but it may require a bit more tweaking to get the desired result.

## Worley Noise
#### Config option: `WORLEY`
#### Speed: Slow! (Average 15ms per chunk)
#### Authors: Steve Worley, Matt Pharr, saybur

Worley noise, also known as cellular noise, is by far the most unique noise algorithm include in STG, but it has the unfortunate downside of being very slow due to the amount of calculations it has to make. It creates valleys and hills based on cellular boundaries, making it much different from the others. It *won't* work out of the box and will require at least some amount of tweaking to get a playable world (If you do run it without changing anything, the range of the generated terrain will be from y200 to y255). If you don't want to do the tweaking yourself, visit the config presets page to find some examples that may work for you. If you want to use Worley noise but are dissatisfied with it's speed, try the [optimizations listed here.](https://github.com/SuperCoder7979/simplexterrain/wiki/Optimization)

## Valoeghese's Value Noise
#### Config option: `VALUE`
#### Speed: Very Fast (Average 5ms per chunk)
#### Author: Valoeghese

Value Noise is much different from the rest because it is not a "true" noise function, instead just being a connection of a few lerps. It creates mostly flat land but also sheer cliffs 50-60 blocks tall. Because of it's simplicity, it generates very quickly. It's fun to use but it may be a bit difficult to play on. It should work out of the box.
