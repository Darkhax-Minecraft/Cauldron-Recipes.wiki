Data Packs are a Vanilla feature which allow users to define additional game data. They can be used to edit recipes such as the Vanilla crafting table recipes or in this case the cauldron recipes added by this mod. You can learn more about how Data Packs work [here](https://minecraft.gamepedia.com/Data_pack). If you are making a Mod Pack I would recommend the [Open Loader](https://www.curseforge.com/minecraft/mc-mods/open-loader) mod for loading your custom data packs into all save files.

## Recipe Files
Cauldron recipes are loaded from JSON data files in the `data/your_namespace/recipes` directory and sub directories. All of the included recipes can be found [here](https://github.com/Darkhax-Minecraft/Cauldron-Recipes/tree/1.15.2/src/main/resources/data/cauldronrecipes/recipes) as examples.

These files follow the vanilla format for recipe files and uses the recipe type of `cauldronrecipes:cauldron_recipe`. The recipe type is a mandatory property for all recipe files.

```json
{
  "type": "cauldronrecipes:cauldron_recipe"
}
```

### Defining Input
The input property is used to define what ingredient is used for this recipe. It can be a specific item, an item tag, or any other valid input for an ingredient. The input is also a mandatory property.

**Item Example**
```json
{
  "type": "cauldronrecipes:cauldron_recipe",
  "input": {
    "item": "minecraft:cyan_concrete_powder"
  }
}
```

**Tag Example**
```json
{
  "type": "cauldronrecipes:cauldron_recipe",
  "input": {
    "tag": "forge:dyes"
  }
}
```

### Defining Fluid Level
You can optionally specify a fluid level, which is used to define how much water the recipe uses. By default this will be 1 if you do not specify it. A vanilla cauldron holds up to 3 levels of fluid.

```json
{
  "type": "cauldronrecipes:cauldron_recipe",
  "input": {
    "item": "minecraft:cyan_concrete_powder"
  },
  "fluidLevel": 2
}
```

### Defining Output
Outputs are defined using the `result` property and are optional. There are many ways to define the results and more than one can be defined using arrays. Any items defined here will always be given to the player.

**Single Item Output**
```json
{
  "type": "cauldronrecipes:cauldron_recipe",
  "input": {
    "item": "minecraft:stick"
  },
  "result": "minecraft:diamond"
}
```

**Multiple Item Output**
```json
{
  "type": "cauldronrecipes:cauldron_recipe",
  "input": {
    "item": "minecraft:stick"
  },
  "result": ["minecraft:diamond", "minecraft:piston"]
}
```

**ItemStack Output**
```json
{
  "type": "cauldronrecipes:cauldron_recipe",
  "input": {
    "item": "minecraft:stick"
  },
  "result": {
    "item": "minecraft:torch",
    "count": 4
  }
}
```

**ItemStack NBT Output**
```json
{
  "type": "cauldronrecipes:cauldron_recipe",
  "input": {
    "item": "minecraft:stick"
  },
  "result": {
    "item": "minecraft:diamond",
    "count": 10,
    "nbt": "{display:{Name:'{\"text\":\"Blue Rocks\"}'}}"
  }
}
```

**Multiple ItemStack Outputs**
```json
{
  "type": "cauldronrecipes:cauldron_recipe",
  "group": "torch_to_stick",
  "input": {
    "item": "minecraft:torch"
  },
  "result": [
    {
      "item": "minecraft:diamond",
      "count": 10,
      "nbt": "{display:{Name:'{\"text\":\"Blue Rocks\"}'}}"
    },
    {
      "item": "minecraft:torch",
      "count": 4
    }
  ]
}
```

### Loot Tables
A loot table can be defined using the `loot` property. This is an optional property that allows you to introduce additional conditions, randomization, and complexity into the output items. The value of this property is simply the name of any loot table.

**Loot Table Example**
```json
{
  "type": "cauldronrecipes:cauldron_recipe",
  "group": "torch_to_stick",
  "input": {
    "item": "minecraft:torch"
  },
  "loot": "minecraft:entities/witch"
}
```

**Note:** Data packs are not limited to existing loot tables! You can define your own arbitrary loot tables by placing a file into the data/your_namespace/loot_tables/ directory or one of it's sub directories. The ID for custom loot tables is based on the name of your file and where you put it. The namespace is your namespace, while the path is everything after the loot_tables folder, **excluding** file extensions. For example data/your_namespace/loot_tables/ores.json would become `your_namespace:ores` and data/your_namespace/loot_tables/cauldron/ores.json would become `your_namespace:cauldron/ores.json`.