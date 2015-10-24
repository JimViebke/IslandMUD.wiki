Some info that may come in handy while exploring the IslandMUD codebase.

***

This table looks terrible.

| name | public constructor? | parent | description |
| --- | --- | --- | --- |
| `Character` | no |  | base class of player characters and all NPC types |
| **`Player_Character` (`PC`)** | **yes** | `Character` | contains data and methods that are common to players |
| `Non_Player_Character` (`NPC`) | no | `Character`| contains data and methods that are common to NPCs |
| `Hostile_NPC` | no |  `Non_Player_Character`| parent of all hostile NPC faction types | 
| `Neutral_NPC` | no |  `Non_Player_Character` | parent of all friendly NPC types | 
| `Hostile_NPC_Bodyguard` | **yes** |  `Hostile_NPC` |  | 
| `Hostile_NPC_Fighter` | **yes** |  `Hostile_NPC` |  | 
| `Hostile_NPC_Worker` | **yes** |  `Hostile_NPC` |  | 

All Character types that can be instantiated are a valid type of unit that can appear in the game.

All Non_Player_Character types that can be instantiated define an `update()` method. When this is called, the NPC executes one action against the game world.

One action is the equivalent of a player character typing a command and hitting return.

***

...