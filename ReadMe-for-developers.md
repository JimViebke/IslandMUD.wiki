This page is under construction and may always be.

***

Building IslandMUD requires a C++14-compliant compiler. VS 15 and g++ 4.9 (`-Wall -Werror`) are known to compile without warnings, and the resulting binaries are known to work on Windows 8.1 and Debian (Raspbian Jesse) respectively.

***

### Base and intermediate character types

| name | is-a | |
| --- | --- | --- |
| `Character` | `Container` | base class of player characters and all NPC types |
| `Non_Player_Character` | `Character`| contains data and methods that are common to all NPCs |
| `Hostile_NPC` | `Non_Player_Character`| contains data and methods that are common to all hostile-faction NPCs |
| `Neutral_NPC` | `Non_Player_Character` | contains data and methods that are common to all neutral NPCs |

### Instantiatable character types

| type | is-a | |
| --- | --- | --- |
| `Player_Character` | `Character` |  |
| `Hostile_NPC_Bodyguard` | `Hostile_NPC` | protects a given target, attacking players that come in range |
| `Hostile_NPC_Corporal` | `Hostile_NPC` | hunts for player characters |
| `Hostile_NPC_Fighter` | `Hostile_NPC` | co-operate in groups to hunt down player characters (probably obsolete) |
| `Hostile_NPC_Worker` | `Hostile_NPC` | constructs and maintains one enemy settlement each |
| ... |  |  |

All types in the second table can appear in the game. All `Non_Player_Character` types that can be instantiated directly provide an `update()` method. When this is called, the NPC executes one "action" against the game world. 

One "action" is the equivalent of a player character typing a command and hitting return.

Bodyguard NPCs coordinate with the NPC to which they've been assigned. Assign one or more to a Worker, and they'll act like guards; assign one or more to a Corporal and they'll act like co-operating soldiers.

***

All items that appear in game derive from the parent Item class.

From the Item class derives Stackable (raw materials), Equipment (equippable items that work as tools and/or weapons), as well as miscellaneous items such as trees, chests, and tables.

Players (humans and NPCs), tables, chests, and rooms all derive from the `Container` type, providing them the ability to own an inventory.

***

...