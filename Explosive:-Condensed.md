# Condensed

A TNT style explosive that is slightly more effective at destroying blocks. By default has an explosion scale of 6. Minecraft is 4 for the TNT block and bit higher for TNT carts based on velocity random.

Now this is not to say it is more effective. It still has to power through a block's explosive resistance. Meaning even a few layers of stone can still stop the explosion. This is due to how explosions are volume driven for energy. 

## Logic (Blast TNT)

Runs a slighly modified version of vanilla's star-pattern raytrace. Using 16 traces per axis allowing for great coverage at smaller scales. However, horrible performance and coverage at larger scales. Only changes to this logic are small and mostly to give better customization. At the end of the day it is TNT logic.


`star-pattern raytrace` -> custom name given to the way the raytrace gives a spiked ball star shape at larger sizes.

### Size 4 vs 6 simulation 

<img src="https://github.com/BuiltBrokenModding/ICBM-Classic/assets/1477330/c3ad798c-0253-4120-b39a-870387a971d1" width="400" /><img src="https://github.com/BuiltBrokenModding/ICBM-Classic/assets/1477330/ac20aa0b-dce5-466b-b41e-55f52bce1d16" width="400" />

Images generated using [ICBM-Classic Calculator Project](https://github.com/DarkGuardsman/ICBM-Mod-Calculator) which simulates explosive effect in a 2D pattern. Allowing for visualization of what the logic does independent from the game engine. The images show the block grid it would effect. As well a heat map of raytrace hits. With the raytraces drawn as line segments to easily see functionality. 

TODO for self: show energy calculations and visually scale each image :)

### Large sizes

At sizes above 6 the logic will start to fail little by little. Resulting in blocks being missed and horrible performance. This is due to how the raytracing logic works. So it is suggested to avoid increasing the scale. Instead it is recommended to introduce a new explosive using a better algorithm. Such as our box wall raytracer or shell pathfinder. Both are able to scale at higher sizes though can see sharp increases in memory usage. With their only limit being volume of integer max. Purely due to the data structures being used to retain positional data during calculations.

Examples of large sizes using TNT blast. As follows scale 8, scale 10, scale 20



<img src="https://github.com/BuiltBrokenModding/ICBM-Classic/assets/1477330/20426b71-8a2f-47be-986e-5b230fa9cfa9" width="400" /><img src="https://github.com/BuiltBrokenModding/ICBM-Classic/assets/1477330/fb214752-96b9-474b-a22a-888f7290a134" width="400" />

<img src="https://github.com/BuiltBrokenModding/ICBM-Classic/assets/1477330/35da8ece-4230-47c6-a306-f5ed64a276de" width="800" />


## Configs

| Name | Default | Purpose |
| - | - | - |
| scale | 6 | Size of the explosive |