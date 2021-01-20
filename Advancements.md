## Built In
These are the built in advancements added by the mod.
- `cauldronrecipes:use_cauldron_first_time` - Given to players when they successfully craft any cauldron recipe for the first time.
- `cauldronrecipes:undyeing` - Given to players when they undye a bed, carpet, and a block of wool.
- `cauldronrecipes:powder_king` - Given to players when they craft concrete of every color using the cauldron.
- `cauldronrecipes:maceration` - Given to players when they craft the deflesh_head recipe.

## Criteria
Advancement Criteria are used to add conditions to an advancement. When the player has met all the criteria of an advancement they will be given that advancement.

### cauldronrecipes:recipe_crafted
This criteria checks if a player has crafted a cauldron recipe. This criteria will be re-evaluated every time a player successfully crafts a recipe using the cauldron.

If no conditions are specified the criteria will be considered met the first time the player crafts any crafting recipe.    
```json
"example": {
    "trigger": "cauldronrecipes:recipe_crafted",
    "conditions": {
    }
}
```

If the `recipe` condition is specified, the condition will only be considered met when the player crafts the recipe with that exact recipe ID.    
```json
"example": {
    "trigger": "cauldronrecipes:recipe_crafted",
    "conditions": {
        "recipe": "cauldronrecipes:undye_beds"
    }
}
```

If the `recipe` condition is specified as an array of recipe IDs the condition will be considered met if the player has crafted any of those recipes.
```json
"example": {
    "trigger": "cauldronrecipes:recipe_crafted",
    "conditions": {
        "recipe": [ "cauldronrecipes:undye_beds", "cauldronrecipes:concrete_blue" ]
    }
}