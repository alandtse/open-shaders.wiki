Welcome to the skyrim-community-shaders wiki!

# Current list of features and versions
Please ensure you match this to avoid compilation errors.

![image](https://github.com/doodlum/skyrim-community-shaders/assets/7086117/50a3ac08-4063-4a91-9aed-feaf7f9f46d2)


| Feature                    | [CS](https://www.nexusmods.com/skyrimspecialedition/mods/86492)         | [ENB](http://enbdev.com/download.html)  | [CS VR](https://www.nexusmods.com/skyrimspecialedition/mods/86492)   |
|----------------------------|------------|------|------|
| Grass Collisions           | Yes        | Yes  | Yes  |
| Grass Lighting             | Yes        | Yes  | Yes  |
| Terrain Parallax           | Yes        | Yes  | Yes  |
| Object Parallax            | Yes        | Yes  | Yes  |
| Water Parallax             | Yes        | Yes  | WIP  |
| Normalmap Shadows          | No         | Yes  | No   |
| Wet Surfaces               | Yes        | Yes  | Yes  |
| Particle Lights            | Yes        | Yes  | Yes  |
| Skylighting                | No         | Yes  | No   |
| Subsurface Scattering      | Yes        | Yes  | Yes  |
| Image Based Lighting       | WIP        | Yes  |      |
| Physically Based Rendering | Beta       | No   |      |
| Ambient Occlusion          | Beta       | Yes  | Beta |
| Depth of Field             | No         | Yes  |      |
| Bloom                      | VHDR       | Yes  | VHDR |
| HDR                        | VHDR       | Yes  | VHDR |
| Adaptation                 | VHDR       | Yes  | VHDR |
| Light Limit Fix            | Yes        | No   | Yes  |
| Screen-Space Shadows       | Yes        | Yes  | Yes  |
| Distant Shadows            | Yes        | Yes  |      |
| Water Blending             | Yes        | Yes  |      |
| Dynamic Cubemaps           | Yes        | Yes  | Yes  |
| Sun Rays                   | No         | Yes  |      |
| Sun Glare                  | No         | Yes  |      |
| Volumetric Rays            | No         | Yes  |      |
| Skin Specular              | WIP        | Yes  |      |
| Cloud Shadows              | WIP        | Yes  |      |
| Procedural Sun             | WIP        | Yes  |      |
| Terrain Blending           | WIP        | Yes  | WIP  |
| Upscaling Technologies     | Compatible | Beta | Yes  |
| Tree LoD Lighting          | Yes        | No   | WIP  |

A graph of potential future features, no gaurantee:
```mermaid
graph LR;
    Def[Deferred]
    Post[Postprocessing]
    TerraBlend[Terrain Blending]
    SSS[Subsurface Scattering]
    SSIL[SSAO/IL]
    Skylighting
    TOD[TOD/Weather]
    VHDR[VHDR Revamp]
    HFog[Simple Height Fog]
    PhySky[Physical Sky]
    MiscWeather[Misc. Weather Elements]
    Vol[Volumetrics Fog/Clouds]
    PBR
    MB[Motion Blur]
    Water[Better Water]
    Sparkly[Sparkly Snow]
    Snow[Better Snow]
    RT[Full Ray Tracing]
    DOF[Depth of Field]
    Bloom[Better Bloom]
    WP[Water Parallax]
    SSR[Better SSR]
    
    SSS-->Snow
    Sparkly-->Snow
    Def-->SSS;
    Def-->SSIL-->Skylighting
    Def-->Water
    Def-->SSR
    Def-->TerraBlend
    PBR-->Sparkly
    PBR-->Water
    TOD-->PhySky
    TOD-->MiscWeather
    TOD-->HFog
    TOD-->Vol
    Post-->MB
    Post-->DOF
    Post-->VHDR-->Bloom
    Post-->TOD
    WP-->Water
```

# Testing

## Dynamic Cubemaps
There is a special test mode that can be activated to turn basically any cubemap surface into a maximum reflective surface. Examples are potions or wine bottles. 
1. Under Advanced -> Shader Defines, enter `TESTCUBEMAP`.
2. Clear Disk Cache, if disk cache enabled.
3. Clear Shader Cache.
4. Examine an object and the environment should be reflected in the item.