# Notice

This FAQ has been moved to the [Modding.wiki](https://modding.wiki/en/skyrim/developers/community-shaders/faq#what-mods-are-incompatible-with-cs). Please go to that page for the most up to date information. The following information is only provided for archive purposes, it is not up to date.

# Installation & compatibility

<details>
  <summary>

## Where can I find the latest CS version?</summary>

  <p>The latest stable version is always on <a href='https://www.nexusmods.com/skyrimspecialedition/mods/86492'>Nexus</a>. If you want your gameplay experience with CS to be stable, use this version.<br>
If you are interested in trying out the latest development or testing versions, those are usually pinned in one channels in the <a href='https://discord.gg/nkrQybAsyy'>CS discord</a>, in the <b>community-forums</b> or in the <b>cs-testing</b> channel. The different channels reflect different development branches. Some are more experimental, some already further down the development road. Read the pinned or accompanying messages to find out which one is the one you would like to try.  <b>If you have concerns about or issues with testing builds, please post about them in the thread that you got the associated build from.</b>
</p>
</details>

<details>
  <summary>

## Why are some mods labeled as CS Official?</summary>

  <p>Because CS is open source, anyone can release their own version so long as they follow the <a href="https://github.com/doodlum/skyrim-community-shaders#license">GPL-3.0 License</a>. This is the benefit of open source.<br>
However, only mods marked as CS Official are released by the official CS team, meet our minimum quality guidelines, and will be tested or supported by the official team on discord.
</p>
</details>

<details>
  <summary>

## How to install Community Shaders?</summary>

  <p>

1.  Uninstall alternative shaders mods, e.g. remove enbseries folder and .ini files<br>
2.  Read the instructions on the <a href='https://www.nexusmods.com/skyrimspecialedition/mods/86492'>mod page</a><br>
3.  Install all necessary <b>Requirements</b> mentioned on the mod page<br>
4.  Install Community Shaders as any other mod<br>
5.  Check <b>Features</b> section on the mod page and install all those you would like to use (generally all). Yes, this is quite a number.<br>
6.  Check the <b>Compatibility</b> section on the mod page. Disable the mods that are not compatible in case you use them.

</p>
</details>

<details>
  <summary>

## Which features are no longer compatible with new versions of CS?</summary>

  <p>

*   Dynamic Cubemaps - Now part of Community Shaders core<br>
*   Complex Parallax Materials - Now part of Community Shaders core<br>
*   Water Blending - Now part of Community Shaders core<br>
*   Vanilla HDR - Replaced with a built-in tonemapper<br>
*   Water Caustics - Now part of Water Effects<br>
*   Water Parallax - Now part of Water Effects<br>
*   Tree LOD Lighting - Now part of Community Shaders core<br>
*   Light Limit Fix - Now part of Community Shaders core (1.4+)
*   Frame Generation - Now part of Upscaling

</p>
</details>

<details>
  <summary>

## What order should CS mods be in?</summary>

  <p>The order does not matter for most part. 'Community Shaders' should be the first CS mod to load so that other CS features overwrite it.<br>
</p>
</details>

<details>
  <summary>

## Are ENB Light, Cubemap Reflections, or Capture Warmer needed with CS?</summary>

  <p>As of CS 1.4, ENB Light is no longer supported. Please use Light Placer.<br>
Cubemap Reflections and Capture Warmer are also no longer required.
</p>
</details>

<details>
  <summary>

## Do I still need Lux split meshes / can I optimize draw calls here?</summary>

  <p>Lux splits bigger meshes into smaller pieces to workaround the limit of allowing only 4 light sources per mesh/object. With smaller objects, chances are better that not too many light sources shed light on an object. However this  increases draw calls, because much more objects must be rendered. CS does not have this limit so it is better to install Lux without the mesh options in the FOMOD.
</p>
<p> Answer from author of Lux (03/11/2024): These meshes main purpose is to help with engine limitations indeed so using CS light limit fix makes them optional.
I'm fixing a lot of vanilla meshes when optimizing them though so you won't have these fixes anymore if you're not installing them. I'm also reworking most mods texture sets because the new meshes have different trishape structures, thus keep in mind that you'll need to delete my own texture set edits on vanilla meshes or they'll be all over the place if not using my meshes.
Split meshes increase drawcalls so it's up to you. I mean if you can survive that you can just keep them. If the performance issue is a priority then you should remove them.

Be careful with injected meshes though, I'm replacing models here and there, so any mesh with non vanilla name should be kept unless you fix that directly in the patch plugin. They're often named Lux\_xxx so they can't be missed. If I remember well I'm using these meshes in Blackreach (mountain stuff) and some floor I needed to replace in a player house (Skyfall Estate).</p>

</details>

<details>
  <summary>

## Does CS work with Skyrim Upscaler?</summary>

  <p>As of CS 1.4, please download and use the official CS Upscaling feature.

For versions older than 1.4, yes, but only the <a href='https://www.nexusmods.com/skyrimspecialedition/mods/80343'>Nexus version</a> of the Upscaler is supported. Other versions may or may not work.
Upscaler's Frame Generation is, however, not supported; it needs to be disabled either in the JSON or in the menu, and a restart is required before installing the upscaler. Go to the location: "SKSE\Plugins\CommunityShaders" and open "SettingsUser.json" (if not present, open "SettingsDefault.json") and set "frameGenerationMode": 0.

</p>
</details>

<details>
  <summary>

## Does CS work with ReShade?</summary>

  <p>Yes. For CS to be compatible with ReShade, the "with full add-on support" version of ReShade must be installed. To have the Reshade effects render below the UI for CS versions older than 1.4, be sure to rename the dxgi.dll to Reshade64.dll. This will also ensure compatibility with the Frame Generation feature.
</p>
</details>

# Configuration

<details>
  <summary>

## How can I open CS menu to change/activate/deactivate some of the effects?</summary>

  <p>Press end key on your keyboard. <br>
If playing in VR, virtual keyboard does not work and the menu is not shown in VR mode. Change to desktop mode and press the key on your physical keyboard.
</p>
</details>

<details>
  <summary>

## Can I also edit settings other than the CS menu?</summary>

  <p>Yes, the first time you change any setting CS generates a settings file "SettingsUser.json" under "SKSE\Plugins\CommunityShaders" in your overwrite folder if using MO2 or Skyrim Data folder if using Vortex. You can edit this file. The default settings are stored under "SKSE\Plugins\CommunityShaders\SettingsDefault.json". It is not the suggested way to edit settings there, but technically possible.
</p>
</details>

<details>
  <summary>

## Do I need to make changes for PP in the ini as I did for Vanilla HDR?</summary>

  <p> No, these settings are not used anymore: fLightingOutputColourClampPostSpec, fLightingOutputColourClampPostEnv, fLightingOutputColourClampPostLit
</p>
</details>

# Development of new features

<details>
  <summary>

## Will new feature X be supported on VR / AE version?</summary>

  <p>New features are usually explored and fleshed out for one version (mostly 1.5.97) in the initial phase. If the team is happy with it and it can be ported features are often enabled for other versions later. But there are no guarantees/commitments.<br>
Be patient and do not try to push
</p>
</details>

<details>
  <summary>

## I have a new idea and would like to have a special effect shader developed!</summary>

  <p>Use this motivation to <a href='https://github.com/doodlum/skyrim-community-shaders/wiki/Developers'>read up on CS development</a> and start your first steps developing your first shader. Please spend some time reading an experimenting on your on to show your engagement and feel free to join the discord to discuss then.<br>
You are also also free to mention your idea within <a href='https://discord.com/channels/1080142797870485606/1173059013261414440'>feature-request section</a> on discord, but please do not engage into discussions with CS developers to analyse for you. They have a big backlog and even more own ideas. Also please do not exert pressure via donations as this is not intended for contract work, but to support overall CS development.
</p>
</details>

# Errors

<details>
  <summary>

## There are strange/broken effect with CS!</summary>

  <p>

1.  Check that the version you are using is supported. Test versions generally support 1.5.97, other versions if explicitly stated<br>
2.  See <a href='https://github.com/doodlum/skyrim-community-shaders/wiki/FAQ#settings-jsons-are-blank--starting-the-game-results-in-a-freeze'>here</a> to validate that configuration files are generated correctly<br>
3.  Delete Shadercache and disk cache as described <a href='https://github.com/doodlum/skyrim-community-shaders/wiki/FAQ#communityshadersjson-is-created-blank--starting-the-game-results-in-a-freeze'>here</a> to regenerate<br>
4.  Make sure that all parts of Community Shaders are of the same version. Read <a href='https://www.nexusmods.com/skyrimspecialedition/mods/86492'>Community Shaders Nexus page</a> to see which mods are part of Community Shaders. You cannot mix parts of different CS versions<br>
5.  Check that the error is really coming from CS. Disable CS and check if the issue is gone.<br>
6.  Make sure that the issue is reproducible and note down how it can be reproduced.<br>
7.  Check that Shaders are loaded without issues when starting Skyrim. Otherwise, please save the CS log file.<br>
8.  If your game crashes, make sure that you use <a href='https://www.nexusmods.com/skyrimspecialedition/mods/59818'>Crash Logger</a>. Do not use Trainwreck. Save your crashlog.
    Report the issue including the logs and steps to reproduce via <a href='https://discord.com/channels/1080142797870485606/1082470370902294600'>User Help</a> channel on discord

</p>
</details>

<details>
  <summary>

## Settings JSONs are blank / starting the game results in a freeze</summary>

<p>

1.  Delete "SettingsDefault.json" and "SettingsUser.json". You can find it under "SKSE/Plugins/CommunityShaders" in MO2 overwrite or Skyrim Data folder. See <a href='https://imgur.com/a/MOGhDmH'>here</a> how to access your Overwrite folder in MO2. Start the game again and check that "SettingsDefault.json" is created with some content (not blank / not 0kb size).<br>
2.  If this does not help, and you are using <a href='https://www.nexusmods.com/skyrimspecialedition/mods/18860'>PrivateProfileRedirector</a> make sure that it is updated to the latest version. Version 0.5.x or lower is known to cause this issue. Please update to version 0.6.x or higher.
3.  Another common issue as of CS version 1.2.0 is due to the game not running in borderless windowed mode, which leads to a blank screen but the game is still running in the background. You can configure it by setting "bBorderless=1" and "bFull Screen=0" in your SkyrimPrefs.ini. If you are using Display Tweaks, make sure it is configured to run in borderless.

</p>
</details>

<details>
  <summary>

## Shaders compilation leads to CTD</summary>

<p>
The shader compiler comes from Microsoft and cannot be fixed by CS team. There are known issues on weaker CPUs if you max out the CPU during compiling. You can try reducing the shader compiler threads ("Background Compiler Threads" & "Compiler Threads") as a workaround. Search for a file "SettingsUser.json" and edit those config values. If you have not yet successfully ran CS and do not have an own config file, edit the "SettingsDefault.json" instead. Both files are located in "SKSE/Plugins/CommunityShaders" in MO2 overwrite or Skyrim Data folder. This is not best practice, and you have to change those values again after your next CS update, but it may bring you past the compilation.
</p>
</details>

<details>
  <summary>

## Shaders failed to compile! Red colored errors!</summary>

<p>
You most likely combined incompatible versions of CS and CS features, or the shadercache did not regenerate after an update. Either use the newest Nexus releases, or a single test build from Discord, never combine them. Delete CS, its features and the "ShaderCache" folder (Overwrite folder in MO2 or Skyrim Data folder) and install CS again without combining versions. If not fixed, follow the steps in the previous answer. Additionally, ensure that no <a href='https://github.com/doodlum/skyrim-community-shaders/wiki/FAQ#which-features-are-no-longer-compatible-with-new-versions-of-cs'>deprecated features</a> are installed.
</p>
</details>
<details>
  <summary>

## How to fix if the eyes of some NPC look strange?

</summary>
  <p>You have two options to fix this:<br>
- Either hide eyecubemap.dds from 'Dynamic Cubemaps - Metal'<br>- Get a mod like <a href='https://www.nexusmods.com/skyrimspecialedition/mods/21833'>Subtle eye cubmap</a> and overwrite 'Dynamic Cubemaps - Metal'</p>
</details>

<details>
  <summary>

## Terrain does not look parallaxed!

</summary>
  <p>

1.  Make sure you're using terrain textures with parallax support, like <a href='https://www.nexusmods.com/skyrimspecialedition/mods/89542'>Atlantean Landscapes</a> and <a href='https://www.nexusmods.com/skyrimspecialedition/mods/88261'>Terrain Blending Fix</a><br>
2.  Under the 'Complex Parallax Materials' tab in the CS menu, make sure 'Enable Terrain' is checked.<br>
3.  If on Skyrim VR, check if bLandSpecular is set to 1 in the SkyrimVR.ini file.

</p>
</details>

<details>
  <summary>

## Parallaxed textures keeps enabling/disabling causing flickering!</summary>

  <p>

Make sure you have installed SSE Engine Fixes

  <details>
    <summary>

## SSE Engine Fixes crashes the game!</summary>

    <p>

1.  Install (Part 1) SSE Engine Fixes
2.  Install (Part 2) Engine Fixes - skse64 Preloader and TBB Lib
3.  Navigate to the location where (Part 1) SSE Engine Fixes is located and go in the folder skse/plugins
4.  Open the file named "EngineFixes.toml" and set the following variables to false: *EnableAchievementsWithMods*, *SaveAddedSoundCategories*, *SaveScreenshots*, save and close the file
     </p>

  </details>
</p>
</details>

<details>
  <summary>

## Strange bright lights / glowing smoke using <a href='https://www.nexusmods.com/skyrimspecialedition/mods/103219'>Extra Particle Lights Pack</a></summary>

  <p>Delete smokeparticle01.ini from Extra Particle Lights Pack</p>
</details>

<details>
  <summary>

## The shadercache is not being generated / CS does not come in effect</summary>

  <p>For beta versions of CS the version numbering does not change. So CS cannot really see when it needs to update the shadercache. Usually deleting the shadercache is sufficient (step 2), but if you want to be on the safe side, also clean disk cache
There are two options to regenerate the shadercache:<br>
1. To regenerate disk cache you can open the CS in-game menu by pressing the end key and chose 'Clear disk cache'.<br>
1. To regenerate the shadercache open your 'overwrite' folder in MO2 as shown <a href='https://imgur.com/a/MOGhDmH'>here</a> or Skyrim Data folder if using Vortex. There should be a folder called "ShaderCache" with many subdirectories and .pso/.vso files in there. To let it regenerate with the next game start, simply delete the complete "ShaderCache" folder.
</p>
</details>

<details>
  <summary>

## Wetness effects look broken, have edgy areas and just completly wrong</summary>

  <p>Make sure that you have disabled Dynamic resolution in your Skyrim.ini [Display] section. It should be bEnableAutoDynamicResolution=0<br>
For nVidia users also make sure that in nVidia control panel the option 'Antialiasing - transparency' is set to off</p>
</details>

<details>
  <summary>

## Tree LoD looks is too dark and looks strange</summary>

  <p>Earlier versions of CS had a special feature for tree LoD lighting which used "complex" texture with diffuse textures in the upper half and normal map texturs in the lower half. Therefore, it was suggested to activate this in Dyndolod. With the unified shader model, this is not required anymore. Hence if you have changed it earlier, make sure that you have set configuration value set like this: <br>
TexGen_SSE.ini:   TreeNormalMaps=0<br>
Dyndolod_SSE.ini: TreeLODComplexAtlas=0</p>
</details>
