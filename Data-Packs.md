Professions are defined by json files in the `modularprofessions` folder of your data packs. 

Each of these files will have one ProfessionDefinition object which must have the following keys:

- [`leveling`](https://github.com/LukeGrahamLandry/modular-professions-mod/wiki/Leveling-Field)
- [`triggers`](https://github.com/LukeGrahamLandry/modular-professions-mod/wiki/Triggers-Field)
- [`unlocked`](https://github.com/LukeGrahamLandry/modular-professions-mod/wiki/Unlocked-Field)

## Json Types

### Object

A map of keys to values. 

```
{
   "name": "Luke",
   "age": 19,
   "favourite fruits": ["lemons", "apples", "mangos"],
   "downloads": {
      "torcherino": 2742128,
      "mimic-mod": 76142
   }
}
```

### ItemCollection(Type)

A special type of object defined by Modular Professions. An ItemCollection describes a group of registry items (Type could be blocks, items, entity types). These will be used in other data types described in this wiki. 

- A specific registered object is referenced by its registry name. For example, `"minecraft:apple"` or `"minecraft:zombie"`
- A tag is referenced by prefixing its registry name with a hashtag. [list of vanilla tags](https://github.com/InventivetalentDev/minecraft-assets/tree/1.18.2/data/minecraft/tags) and [list of forge tags](https://forge.gemwire.uk/wiki/Tags/1.18). For example, `"#minecraft:sapplings"` or `"#forge:chests"`
- All entries in a mod are referenced by just its mod id. For example, `"botania"`
