| name | alias | public constructor? | parent | description |
| --- | --- | --- | --- | --- |
| `Character` |  | no |  | contains data and methods that are common to players and NPCs |
| `Player_Character` | `PC` | yes | `Character` | contains data and methods that are common to players  |
| `Non_Player_Character` | `NPC` | no | `Character`| contains data and methods that are common to NPCs |

- `Character` contains data and methods that are common to players and NPCs. This is never instantiated directly.- 
- `Player_Character` or `PC` contains data and methods that are common only to players. This is instantiated
