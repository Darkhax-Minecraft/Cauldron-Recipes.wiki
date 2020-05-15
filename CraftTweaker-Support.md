As of V1.0.2 this mod has built in support for CraftTweaker. CraftTweaker is a very popular scripting framework for Minecraft that allows packs and servers to heavily customize the game. With CraftTweaker you will be able to easily add and remove the available recipes.

## Adding Recipes
There are four components which make up a cauldron recipe.
- *id* - A namespace ID for the recipe. This must be unique, all lowercase, and in the namespace format. `yourpack:some_recipe`
- *input* - The input for the recipe, this can be a tag, a specific item, or any valid ingredient type.
- *fluidLevel* - The amount of fluid the recipe takes from the cauldron. This is optional and defaults to 1 and maxes out at 3. 
- *outputs* - The items to give to the player. This can be one item or multiple items.

### Examples
```zenscript
val cauldron = <recipetype:cauldronrecipes:cauldron_recipe>; // Only needed once!!!!

// One item to one output. Default fluid level.
cauldron.addRecipe("examplepack:dirt_to_diamonds", <item:minecraft:dirt>, <item:minecraft:diamond>);

// One item to multiple output. Default fluid level.
cauldron.addRecipe("examplepack:sticks_to_stones", <item:minecraft:stick>, [<item:minecraft:stone>, <item:minecraft:cobblestone>]);

// Tag entry to one item and 2 fluid levels.
cauldron.addRecipe("examplepack:glass_to_quartz", <tag:forge:glass>, 2, <item:minecraft:quartz>);

// Tag entry to multiple items and 3 fluid levels.
cauldron.addRecipe("examplepack:heads_to_beds", <tag:forge:heads>, 3, [<item:minecraft:white_bed>, <item:minecraft:red_bed>]);
```

## Removing Recipes
All the standard ways of removing recipes are also supported here. 

```zenscript
val cauldron = <recipetype:cauldronrecipes:cauldron_recipe>; // Only needed once!!!!

// Removes any recipe with the specified output.
cauldron.removeRecipe(<item:minecraft:diamond>);

// Removes any recipe by it's recipe ID.
cauldron.removeByName("cauldronrecipes:lava_to_obsidian");

// Removes any recipe from a mod.
cauldron.removeByModid("minecraft");

// Removes everything.
cauldron.removeAll();
```