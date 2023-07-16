### THIS WILL LIKELY CAUSE GRAPHICAL ISSUES AND/OR GAMEPLAY ISSUES
You can still report issues, but I will probably not be able to fix anything caused by Optifine.
If you run into a bug while using this, please test it without Optifine.

Tested in pack version 0.1.2 with Optifine 1.7.10 HD_U_E7 and BSL v8.2.04
- <https://optifine.net/adloadx?f=OptiFine_1.7.10_HD_U_E7.jar>
- <https://www.curseforge.com/minecraft/customization/bsl-shaders/files/4573995>

Edit `config/archaicfix.cfg` and change the following settings from `true` to `false`:

```
B:enableOcclusionTweaks=false
B:enableThreadedChunkUpdates=false
```

Add `OptiFine_1.7.10_HD_U_E7.jar` to the mod folder, and `BSL_v8.2.04.zip` to the shaderpacks folder.
You can either create the folder manually or just start the game once to create it.
Then you can enable BSL in Options > Video Settings > Shaders