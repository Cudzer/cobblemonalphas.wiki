### Adding new Alphas / modifying existing Alphas
You can define new Alphas or modify existing Alphas via a datapack. The folder structure should be as follows:

<your-datapack>/data/cobblemonalphas/alphas/

All the definitions for extra Alphas should go into the alphas directory. The alpha definition is a json file that is structured as follows

```
    {
      "species": "<enter species here>",
      "level": "50-60",
      "spawnUnderground" : false,
      "herdMembers": [
        {
          "species": "<herd member 1 species>",
          "level": "15"
        },
        {
          "species": "<herd member 2 species>",
          "level": "25-30"
        }
      ],
      "biome": [
        "minecraft:plains",
        "minecraft:meadow"
      ]
    }
```

You can also see the structure in the [example datapack](https://github.com/Cudzer/cobblemonalphas/tree/alphas-1.2/datapack-example/alphaAdditions) section in the repository.


### Notes on definition file

- To modify an existing Alpha, simply save the file with the same name as the existing Alpha. All default Alpha definitions are named: "alpha_<pokemon_name>.json" where <pokemon_name> is the name of the Alpha you want to change.

- The herd members list can be empty if you do not want any extra Pokemon to spawn with the Alpha.

- Herd members will randomly be chosen from the pool provided for up to a maximum of 5 herd members.

- Cobblemon forms and aspects are not currently supported.

- The biome list can include modded biomes.