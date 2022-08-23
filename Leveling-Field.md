The `leveling` field is an object that describes how quickly you gain levels in this profession.  

The `type` key can be any of the following options.


### `linear`

- `scale`: number. how much xp you must gain to unlock the next level. `totalXP = x * scale`

5 = 5, 10, 15, 20...
10 = 10, 20, 30, 40...

### `power`

- `scale`: number. the total amount of xp required to be at each level will scale polynomially based on this. `totalXP = x ^ scale`

2 = 1, 4, 9, 16...
3 = 1, 8, 27, 64...