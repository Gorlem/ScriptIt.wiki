Key | Type | Description
----|------|------------
`player.health` | `float` | Ranges from 0 - 20
`player.hunger` | `int` | Ranges from 0 - 20
`player.saturation` | `float` | 
`player.armor.value` | `int` | Ranges from 0 - 30
`player.gamemode` | `string` | Can be `survival`, `creative`, `adventure` or `spectator`
`player.position` | `Position` | See [Position](Type-Definitions#position)
`player.yaw` | `float` | Can be set with `player.look`
`player.pitch` | `float` | Can be set with `player.look`
`player.main_hand` | `Item` | [Item](Type-Definitions#item) in main hand
`player.off_hand` | `Item` | [Item](Type-Definitions#item) in secondary hand
`player.armor.helmet` | `Item` | [Item](Type-Definitions#item) used as helmet
`player.armor.chestplate` | `Item` | [Item](Type-Definitions#item) used as chestplate
`player.armor.leggings` | `Item` | [Item](Type-Definitions#item) used as leggings
`player.armor.boots` | `Item` | [Item](Type-Definitions#item) used as boots
`player.biome` | `Biome` | See [Biome](Type-Definitions#biome)
`player.total_experience` | `int` | Amount of total xp collected
`player.experience_progress` | `float` | Progress until next level
`player.experience_level` | `int` | Current xp level
`player.look(float yaw, float pitch)` | `null` | Looks in the given direction
`player.target()` | `Target` | Returns the block the player currently targets, see [Target](Type-Definitions#target)