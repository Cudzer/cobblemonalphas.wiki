Included in the mod is a spawner block that works similarly to the Apotheosis Boss spawner. When you approach the spawner in survival or adventure mode, the spawner will trigger and a random Alpha will be chosen and spawned.

The block isn't available in any creative menu or through REI/JEI, but you can get it via the /give command:
```
/give @p cobblemonalphas:alpha_spawner 
```
***
From version 1.2 onwards, you can also specify the alpha that will be spawned from the block through Minecraft's custom data fields:

```
/give @p cobblemonalphas:alpha_spawner[minecraft:custom_data={AlphaId:"cobblemonalphas:alpha_charizard"}] 
```

This command will give you a spawner block that will always spawn an Alpha Charizard. Datapack alphas are also supported with this command. You will just need to specify your namespace instead of cobblemonalphas:

`[minecraft:custom_data={AlphaId:"<your_datapack_namespace>:<your_custom_alpha>"}]`
***
If you are in **creative** or **spectator** mode the spawner trigger will not happen