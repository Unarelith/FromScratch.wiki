## Register a new Barrel type

`fs_barrel.register_barrel(node_name, node_description, node_texture)`

## Register a new Crucible type

`fs_crucible.register_crucible(node_name, node_infos)`

`node_infos` is a table containing these fields:
- `name`: human readable name like `Wooden Crucible`
- `input`: name of the node allowed for input
- `fluid`: name of the output fluid (currently only `water` and `lava` are supported)
- `tiles`: same thing as in `minetest.register_node`