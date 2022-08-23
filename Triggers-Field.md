The `triggers` field in your ProfessionDefinition is a list of TriggerDefinition objects.  

A TriggerDefinition describes an event will cause the player to gain xp in this profession.  

- `amount`: number. How much profession xp will be awarded when the trigger fires
- `type`: string. One of the values described below. Each type of trigger has different fields that can be configured. 
