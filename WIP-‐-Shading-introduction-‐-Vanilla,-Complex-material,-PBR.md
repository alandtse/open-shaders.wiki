This page aims to intuitively explain how shading works in vanilla Skyrim, what Complex Material adds, and their differences to PBR. It includes the basics of how the light that hits objects is calculated, how textures control the look of objects, and shortly about the meshes' role in this. I will try to keep it as approachable as possible, applicable outside Skyrim where relevant, and include references for further reading. All of this will be informal and dumbed down, to get a deeper understanding I recommend [pbr-book.org](https://pbr-book.org/) and [ Advanced Global Illumination ](https://www.taylorfrancis.com/books/mono/10.1201/9781315365473/advanced-global-illumination-philip-dutre-philippe-bekaert-kavita-bala).

## Lighting in general

For a very simplified model of lighting, light can be considered to be made up of rays that travel in straight paths at infinite speed. To simplify further, light can be divided into direct and indirect. Direct light hits a surface right after being emitted; this can also be called local illumination. Indirect light, also bounce light or global illumination, is light that arrives at the surface after bouncing around the scene. 

![path8077](https://github.com/user-attachments/assets/caa98530-21e4-4e1d-a2a8-a98c3312661b)

**Direct light** is simple: we can determine if a surface is lit based on the angle between the surface and the light ray and the distance from the light source. The surface can also be occluded by another object - in Skyrim, some lights render shadow maps to be able to check if a surface is in shadow.

**Indirect light** is harder, and Skyrim uses an extremely simple way to approximate it. An **ambient** color is used as a replacement for any light bouncing around in the scene. In some cases Skyrim uses six colors, one for each axis (i.e. one applied to each side of a cube). These colors are set by artists and have no real connection to what is actually in the scene. **Ambient occlusion** 'occludes' or 'shadows' the ambient light, and is a way to make indirect lighting more believable. Skyrim includes SSAO, which darkens edges and corners to approximate less light getting into those places. ENB and Community Shaders have more advanced ways to improve indirect lighting.

## Shortly about color spaces

Colors and our perception of them is extremely complicated ([just look at this article series](https://www.handprint.com/HP/WCL/color1.html)). There are [many](https://en.wikipedia.org/wiki/List_of_color_spaces_and_their_uses) color spaces (representations of color) used for various purposes. For now, let's ignore everything except one thing - sRGB or linear space ([detailed introduction](https://blog.johnnovak.net/2016/09/21/what-every-coder-should-know-about-gamma/)). 

sRGB:
* Represents how we see color - 2x higher value looks 2x brighter
* Doing math with it doesn't make much sense

Linear:
* Represents how light intensity works - 2x higher value is (but does not look) 2x more intense
* Math works correctly 

To see color correctly, it needs to be in sRGB, to do calculations correctly, it needs to be in linear. Converting between them is simple but might have been more expensive on old hardware. If you ever see a texture that is really dark and saturated or very bright and desaturated, it might be in the wrong space.

## Shortly about texture channels

Textures have up to 4 channels - RGBA (red, green, blue, alpha). Each channel can be interpreted as a grayscale image. Grayscale textures are usually saved as R or RGB where all channels have the same value. There can be some exotic combinations of channels, but in Skyrim modding you will see textures with R, RGB, or RGBA channels.

There is no real difference between the channels and sometimes it is convenient to put unrelated data in each channel (channel packing). In normal images, the A channel is used for transparency, so image editors usually treat it differently from the other channels. 

## Texture types used in shading

TBD