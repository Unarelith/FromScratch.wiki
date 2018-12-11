# `fs_barrel`

## Register a new Barrel type

- `fs_barrel.register_barrel(name, infos)`

Example:
```lua
fs_barrel.register_barrel("fs_barrel:barrel_wood", {
	name = "Wooden Barrel",
	texture = "default_wood.png",
	accepted_fluids = {"default:water_source"},
})
```

# `fs_crucible`

## Register a new Crucible type

- `fs_crucible.register_crucible(node_name, node_infos)`

`node_infos` is a table containing these fields:
- `name`: human readable name like `Wooden Crucible`
- `input`: name of the node allowed for input
- `fluid`: name of the output fluid (currently only `water` and `lava` are supported)
- `tiles`: same thing as in `minetest.register_node`

Example:
```lua
fs_crucible.register_crucible("fs_crucible:crucible", {
	name = "Crucible",
	input = "default:cobble",
	fluid = "lava",

	tiles = {
		-- up, down, right, left, back, front
		"fs_crucible_top.png",
		"fs_crucible_top.png",
		"fs_crucible_side.png",
		"fs_crucible_side.png",
		"fs_crucible_side.png",
		"fs_crucible_side.png"
	},
})
```

# `fs_sieve`

## Register new Ore Pieces

- `fs_sieve.register_ore_piece = function(name, description, color, lump)`

Example:
```lua
fs_sieve.register_ore_piece("gold_ore", "Gold Ore Piece", "#ffff00", "default:gold_lump")
```

# `fs_core`

## Register a new Infested Leaves type

- `fs_core.register_infested_leaves_type(leaves_name, node_name, texture, special_texture)`

Example:
```lua
fs_core.register_infested_leaves_type("default:leaves", "fs_core:infested_leaves", "default_leaves.png", "default_leaves_simple.png")
```

## Subentity system

### Register a new subentity

- `fs_core.register_subentity(name, width, height, default_item)`

Example:
```lua
fs_core.register_subentity("fs_barrel:barrel_entity", 10 / 16, 12 / 16, "default:dirt")`
```

### Helper functions

- `fs_core.get_subentity(pos, name)`
- `fs_core.remove_subentity(pos, name)`

## Misc

- `fs_core.drop_item_stack(pos, itemstack)`
- `fs_core.give_item_to_player(player, handstack, itemstack)`

# More stuff to come

Well this API is currently quite small but I've already planned a few things, like:
- Custom recipe creation for barrels/crucibles
- Drop modification and custom blocks for sieve