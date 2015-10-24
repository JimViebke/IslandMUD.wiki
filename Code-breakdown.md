Some info that may come in handy while exploring the IslandMUD codebase.

This table looks terrible.

| name | alias | public constructor? | parent | description |
| --- | --- | --- | --- | --- |
| `Character` |  | no |  | contains data and methods that are common to players and NPCs |
| `Player_Character` | `PC` | `yes` | `Character` | contains data and methods that are common to players  |
| `Non_Player_Character` | `NPC` | no | `Character`| contains data and methods that are common to NPCs |
| `Hostile_NPC` | | no |  `Non_Player_Character`| contains data and methods that are common to the enemy faction | 
| `Neutral_NPC` | | no |  `Non_Player_Character` | contains data and methods that are common to friendly NPCs | 

All Character types that can be instantiated are a valid type of unit that can appear in the game.

All Non_Player_Character types that can be instantiated define an `update()` method. When this is called, the NPC executes one action against the game world.

One action is the equivalent of a player character typing a command and hitting return.