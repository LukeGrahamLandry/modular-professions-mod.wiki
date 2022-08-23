The `unlocked field is a list of UnlockedGroupDefinitions. Each entry describes which things are unlocked at that level in the profession. 

Each UnlockedGroupDefinition may have the following keys. 

- `craft`: ItemCollection(Item). allows you to craft these items.
- `item_use`: ItemCollection(Item). allows you to right and left click while holding these items.
- `block_use`: ItemCollection(Block). allows you to right click on these blocks. 

Any action that is specified as unlocked by any level of any profession will not be possible by players that don't have at least that level. If an action is unlocked in multiple places, the players only need to meet one of them. 