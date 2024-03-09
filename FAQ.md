<details>
#  <summary>I get a strange/broken effect with CS</summary>
  <p>1. Check that the version you are using is supported. Test versions are only supported with 1.5.97<br>
2. Make sure you deleted shadercache and let it regenerate newly<br>
3. Make sure that all shaders are of the same version. You cannot mix parts of different CS versions<br>
4. Check that the error is really coming from CS. Disable CS and check if the issue is gone.<br>
5. Make sure that the issue is reproducable and not done how it can be reproduced.<br>
6. Check that Shaders are loaded without issues when starting Skyrim. Otherwise, please save the log<br>
7. If your game crashes, make sure that you use <a href='https://www.nexusmods.com/skyrimspecialedition/mods/59596'>Crashlogger</a>. Do not use Trainwreck. Save your crashlog. 
Report the issue including the logs and steps to reproduce via <a href'https://discord.com/channels/1080142797870485606/1082470370902294600'>User Help</a> channel on discord
</p>
</details>


<details>
  <summary>How can I fix if the eyes of some NPC look strange?</summary>
  <p>You have two options to fix this.
Either hide eyecubemap.dds from 'Dynamic Cubemaps - Metal' or get a mod like <a href='https://www.nexusmods.com/skyrimspecialedition/mods/21833'>Subtle eye cubmap</a> and overwrite 'Dynamic Cubemaps - Metal'</p>
</details>

<details>
  <summary>My terrain does not look parallaxed</summary>
  <p>1. Use terrain textures with parallax support, like <a href='https://www.nexusmods.com/skyrimspecialedition/mods/89542'>Atlantean Landscapes</a><br>
2. Take a look at CS config file. Where it says 'EnableTerrain' the value must be 1. If not change 0 -> 1 and save the file.<br>
3. Check SkyrimVR.ini and make sure the following config is set bLandSpecular=1
</p>
</details>

<details>
  <summary>Do I still need ENB light</summary>
  <p>With the latest CS beta ENB light is not needed anymore as LLF covers lights for those meshes
</p>
</details>

