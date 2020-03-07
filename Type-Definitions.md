# Biome
Key | Description
----|------------
`id` | Interal id
`name` | Display name
`category` | Category

# Item
Key | Type | Description
----|------|------------
`amount` | `int` | Amount of items
`max_amount` | `int` | Highest amount of items per stack
`cooldown`| `int` | Time remaining
`damage` | `int` | Current damage value of item
`max_damage` | `int` | Total amount of possible uses before the tool breaks
`repair_cost` | `int` | Cost of repairing the tool
`max_usetime` | `int` | Duration it takes to eat the food
`rarity` | `string` | Rarity of item
`enchantments` | `list<Enchantment>` | See [Enchantment](#enchantment)
`is_enchantable` | `bool` | Whether the tool can be enchanted
`is_food` | `bool` | Whether the item is eatable
`is_stackable` | `bool` | Whether the stack can contain multiple items
`id` | `string` | Id of the item

# Enchantment
Key | Type | Description
----|------|------------
`name` | `string` | Full name with level as roman numeral
`level` | `int` | Level as a number
`min_level` | `int` | Lowest possible level
`max_level` | `int` | Highest possible level
`is_cursed` | `bool` | Whether the enchantment is cursed
`is_treasure` | `bool` | Whether the enchantment is treasure

# Block
Key | Type | Description
----|------|------------
`item` | `Item` | See [Item](#item)
`properties` | `map<string,string>` | Mapping of properties to their value

# Entity
Key | Type | Description
----|------|------------
`name` | `string` | Name of entity
`uuid` | `string` | Unique identifier

# Position
Key | Type | Description
----|------|------------
`x` | `double` | x position
`x` | `double` | x position