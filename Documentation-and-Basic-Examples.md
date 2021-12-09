Here are some explanations and examples on how to use LootGoblin.

For the API docs, visit https://lootgoblin.theonlytails.com/.

## Loot Tables and Loot Pools

To create a `LootTable`, all you need to do is call the `lootTable` function (or `lootTableBuilder` for a `LootTable.Builder`) and pass in the parameter set you want (the `LootParameterSets` class contains the vanilla sets).
To add a `LootPool` to that loot table, call `pool` inside the `lootTable` function block.

The rolls field of the loot pool is set as an optional parameter of `pool`, which is by default `1`.

```kotlin
lootTable(LootParameterSets.BLOCK) {
    pool { 
        // this creates a new loot table with a pool that has 1 roll.
    }
}
```

The generated JSON:
```json
{
  "type": "minecraft:block",
  "pools": [
    {
      "rolls": 1
    }
  ]
}
``` 


*From now on, assume as if every code block is wrapped in the loot table block (unless specified otherwise), and the generated JSON is after the `rolls` field.*

## Loot Entries

There are multiple types of [loot entries](https://minecraft.fandom.com/wiki/Loot_table#Tags) - some support loot functions, and some don't.
To create a new loot entry, choose which type you want: `item`, `tag`, `loot_table`, `dynamic`, `alternatives` or `empty`.

To set the weight and quality of an entry, you can either use the explicit `setWeight` and `setQuality` methods, or you can pass them in as optional parameters (by default, `weight` is 1 and `quality` is 0).

*Important note: By default, the functions that create the entries also add them to the enclosing pool, which is not ideal if you want to create an `alternatives` entry. If you want to use the entry without adding it to the pool, set the optional parameter `addToPool` to `false`.*

```kotlin
pool {
    itemEntry(Items.STICK /* this is an example item, of course */)
    tagEntry(ItemTags.PLANKS)
    tableEntry(ResourceLocation("grass_block"))
    alternativesEntry(itemEntry(Items.STICK, addToPool = false))
    dynamicEntry(ShulkerBoxBlock.CONTENTS) // I couldn't find any other example of this being used in vanilla.
    emptyEntry(weight = 2, quality = 2)
}
```

The generated JSON:
```json
"entries": [
  {
    "type": "minecraft:item",
    "name": "minecraft:stick"
  },
  {
    "type": "minecraft:tag",
    "name": "minecraft:planks",
    "expand": true
  },
  {
    "type": "minecraft:loot_table",
    "name": "minecraft:grass_block"
  },
  {
    "type": "minecraft:alternatives",
    "children": [
      {
        "type": "minecraft:item",
        "name": "minecraft:stick"
      }
    ]
  },
  {
    "type": "minecraft:dynamic",
    "name": "minecraft:contents"
  },
  {
    "type": "minecraft:empty",
    "weight": 2,
    "quality": 2
  }
]
```

## Loot Conditions

[Loot Conditions](https://minecraft.fandom.com/wiki/Predicate) can be applied to both loot pools and loot entries. Some take special values, most notably a type of predicate (although, some conditions take numerical values, like percentages, or no parameters at all).

Here's how you apply a condition to a loot pool and a loot entry:
```kotlin
pool {
    itemEntry(Items.STICK) {
        condition { randomChance(0.1f) }
    }

    condition { survivesExplosion() }
}
```

The generated JSON:
```json
"entries": [
  {
    "type": "minecraft:item",
    "conditions": [
      {
        "condition": "minecraft:random_chance",
        "chance": 0.1
      }
    ],
    "name": "minecraft:stick"
  }
],
"conditions": [
  {
    "condition": "minecraft:survives_explosion"
  }
]
```

## Loot Functions

[Loot Functions](https://minecraft.fandom.com/wiki/Item_modifier) represent actions that can be applied to loot pools and (some) loot entries.

Here's how you apply a function to a loot pool and a loot entry:
```kotlin
pool {
    itemEntry(Items.STICK) {
        function { explosionDecay() }
    }

    function { setConstantCount(2) } // this is a shortened form of setCount(constantCount(2))
}
```

The generated JSON:
```json
"entries": [
  {
    "type": "minecraft:item",
    "functions": [
      {
        "function": "minecraft:explosion_decay"
      }
    ],
    "name": "minecraft:stick"
  }
],
"functions": [
  {
    "function": "minecraft:set_count",
    "count": 2
  }
]
```

## Miscellaneous

Here are some extra utility functions put into the library:

- `hasSilkTouch` - creates the condition that checks whether the breaking tool has silk touch applied or not, saving you the hassle of making it yourself (Note: this is a property, note a function).

- `function` and `condition` - you can use the vararg versions of those to add multiple functions/conditions to a pool/entry.

- `constantRange`, `uniformGenerator`, and `binomialRange` - create the 3 implementations of `NumberProvider`.

- `intClamper`, `intClamperLower`,`intClamperUpper` and `intValue` - create `IntClampers` with both bounds, just a lower bound, just an upper bound, or an exact value.

- `setConstantCount`, `setBinomialCount` and `setUniformCount` - instead of having to create a `setCount` function and immediately pass in a range, just pass in the parameters of that range.