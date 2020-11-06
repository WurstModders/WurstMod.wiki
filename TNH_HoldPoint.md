# TNH_HoldPoint

| Gamemode       | Minimum Instances | Maximum Instances |
| :------------: | :---------------: | :---------------: |
| Sandbox        |        0          |         0         |
| Take and Hold  |        2          |    Unlimited      |

## Description
TNH_HoldPoint describes all features of a hold point in Take and Hold.

## Field Breakdown
- **Bounds:** A set of DISABLED GameObjects using meshes with no colliders that encompass the entire Hold Point.
- **NavBlockers:** A DISABLED parent object with DISABLED children. These become active during a Hold, and have colliders on the `NavBlock` layer to prevent the player from leaving the hold area. Place collider objects on the entrances to a hold point. _MINIMUM: 0_
- **BarrierPoints:** Parent container for barriers. All children of this object must be `TNH_DestructibleBarrierPoint`. _MINIMUM: 0_
- **CoverPoints:** Parent container for cover points. All children of this object must be `AICoverPoint`. _MINIMUM: 0_
- **SpawnPoint_SystemNode:** System node spawns here. Place on the floor since it will hover above.
- **SpawnPoints_Targets:** Parent container for encryption spawns. Children of this object should just be empty GameObjects. _MINIMUM: ???_
- **SpawnPoints_Turrets:** Unused?
- **AttackVectors:** Parent container for AttackVectors. All children of this object must be `AttackVector`. _MINUMUM: 2?_
- **SpawnPoints_Sosigs_Defense:** Parent container for Sosigs. Children of this object should just be empty GameObjects. _MINIMUM: 9 in code, but fewer shouldn't cause errors._

## Usage
These are annoying to set up manually. You are heavily encouraged to simply modify the included hold point prefab to meet your needs.