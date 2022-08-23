The `triggers` field in your ProfessionDefinition is a list of TriggerDefinition objects.  

A TriggerDefinition describes an event will cause the player to gain xp in this profession. It must have the following keys

- `amount`: number. How much profession xp will be awarded when the trigger fires
- `type`: string. Any one of the values described below. Each type of trigger has different fields that can be configured. 

### modularprofessions:crafting

Fires when the player crafts an item. 

- `input`: ItemCollection(Item). fires when the player crafts using any of these as an ingredient
- `output`: ItemCollection(Item). fires when the player crafts any of these items

### modularprofessions:block

- `placed`: ItemCollection(Block). fires when the player places any of these blocks
- `broken`: ItemCollection(Block). fires when the player breaks any of these blocks
- `allowSilkTouch`. boolean, default=false. should the break trigger fire if you are using silk touch (lets you stop players exploiting breaking the same ore over and over) 
- `state`. map of block state property keys to values. only fires if the block has the properties. example: `{"broken": ["minecraft:wheat"], "state": {"age": 7}}` would only match fully grown wheat. if it matches a block that is missing some property in the state map, that check will be skipped and the trigger will fire. 

### modularprofessions:deal_damage

Fires when the player damages an entity.

- `entity`: ItemCollection<EntityType>. Fires when the player attacks any of these entities. Defaults to matching anything.
- `weapon`: ItemCollection<EntityType>. Fires when the player attacks with any of these items. Defaults to matching anything. (can be used so you don't incentivise using weaker weapons to get more hits and get more xp)
- `multiplyXpByDamage`: boolean, default=false. Should the amount of xp awarded increase when the player deals more damage

### modularprofessions:kill

Fires when the player kills an entity.

- `entity`: ItemCollection<EntityType>. Fires when the player attacks any of these entities. Defaults to matching anything.
- `weapon`: ItemCollection<EntityType>. Fires when the player attacks with any of these items. Defaults to matching anything. (can be used so you don't incentivise using weaker weapons to get more hits and get more xp)
