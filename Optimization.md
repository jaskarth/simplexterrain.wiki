Sometimes the noise function doesn't perform as fast as you need it to. In those cases, you can try the things listed below to speed up your noise generation:

### 1. Set `useDetailNoise` to false in the config
Detail noise uses a 2nd noise function to generate more natural terrain. If you are okay with the terrain looking artifical you can set it to false to improve performance.

### 2. Set `baseOctaveAmount` lower in the config while increasing `scaleAmplitudeHigh` and `scaleAmplitudeLow`
Each octave is it's own noise generator, adding to the computation time needed. Reducing the octave amount reduces the height variation, so you have to offset that with `scaleAmplitudeHigh` and `scaleAmplitudeLow`, unless you want flatter terrain.

### 3. Set `noiseGenerationThreads` to the amount of **physical cores** you have in your computer
This allows Simplex Terrain to use more cores of your computer when generating terrain, making terrain generation faster.