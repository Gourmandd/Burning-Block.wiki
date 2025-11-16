Welcome to the Burning Block wiki!

This documents how to define custom conversions with data packs.

# Block Tags

The block tags (as seen in ``src/main/resources/data/burningblock/data/tags/block/burns_into/``) define which blocks when burnt (so they have to be flammable blocks) they are turned into, these are more blocks added by the mod.
Example: ``burningblock:burns_into/ash``
```
{
  "replace": true,
  "values": [
    "#minecraft:flowers"
  ]
}
```
Note: If you want to only add entries and not override the tag ``replace`` should be ``false``.

# Data Maps

There are two configurable data maps (as seen in ``src/main/resources/data/burningblock/data/data_maps/block/``) are, ``adjacent-burning`` and ``burning``.

``burning`` defines which block a block turns into after an adjacent block was burnt. The input block has to be flammable.
Example:
```json
{
  "values": {
    "minecraft:oak_planks": {
      "result": "minecraft:iron_block"
    }
  }
}
```  

``adjacent_burning`` defines which block a block turns into after being burnt. The input block doesn't need to be flammable.
Example:
```json
{
  "values": {
    "minecraft:grass_block": {
      "result": "burningblock:charred_grass"
    }
  }
}
```  

