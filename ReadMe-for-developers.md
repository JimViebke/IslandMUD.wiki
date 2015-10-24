Some info that may come in handy while exploring the IslandMUD codebase.

***

This table looks terrible.

| name | parent | description |
| --- | --- | --- |
| `Character` |  | base class of player characters and all NPC types |
| **`Player_Character` (`PC`)** | `Character` | contains data and methods that are common to players |
| `Non_Player_Character` (`NPC`) | `Character`| contains data and methods that are common to NPCs |
| `Hostile_NPC` | `Non_Player_Character`| parent of all hostile NPC faction types |
| `Neutral_NPC` | `Non_Player_Character` | parent of all friendly NPC types |
| **`Hostile_NPC_Bodyguard`** | `Hostile_NPC` | protects a given target |
| **`Hostile_NPC_Fighter`** | `Hostile_NPC` | co-operate in groups to hunt down player characters |
| **`Hostile_NPC_Worker`** | `Hostile_NPC` | constructs and maintains one enemy settlement each |

All bold types can be instantiated directly, and are a valid type of unit that can appear in the game. All Non_Player_Character types that can be instantiated provide an `update()` method. When this is called, the NPC executes one "action" against the game world. 

One "action" is the equivalent of a player character typing a command and hitting return.

***

...