Some info that may come in handy while exploring the IslandMUD codebase.

***

These tables look terrible.

### Base and intermediate character types

| name | parent | description |
| --- | --- | --- |
| `Character` | `Container` | base class of player characters and all NPC types |
| `Non_Player_Character` | `Character`| contains data and methods that are common to all NPCs |
| `Hostile_NPC` | `Non_Player_Character`| contains data and methods that are common to all hostile-faction NPCs |
| `Neutral_NPC` | `Non_Player_Character` | contains data and methods that are common to all neutral NPCs |

### Directly instantiatable character types

| name | parent | description |
| --- | --- | --- |
| `Player_Character` | `Character` |  |
| `Hostile_NPC_Bodyguard` | `Hostile_NPC` | protects a given target |
| `Hostile_NPC_Corporal` | `Hostile_NPC` | hunts for player characters |
| `Hostile_NPC_Fighter` | `Hostile_NPC` | co-operate in groups to hunt down player characters |
| `Hostile_NPC_Worker` | `Hostile_NPC` | constructs and maintains one enemy settlement each |
| ... |  |  |

All types in the second table can appear in the game. All `Non_Player_Character` types that can be instantiated directly provide an `update()` method. When this is called, the NPC executes one "action" against the game world. 

One "action" is the equivalent of a player character typing a command and hitting return.

***

...