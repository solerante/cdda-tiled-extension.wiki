## Start Here

### How to start
1. Set the path to the current project
2. Import a tileset
3. Import a map or make an empty map
4. Edit map using tiles, objects, and properties
5. Export map as cdda map

## Tiled to CDDA: what goes where?
CDDA maps are stored in JSON files. Multiple maps can be defined in each file. Each map corresponds to a Group Layer (a layer folder) and the name of the group layer is the name of the `om_terrain`.

### CDDA data in Custom Properties
#### Custom Properties of the Group Layer.

- `fill_ter` -  The 'fill_ter' layer with tiles is just cosmetic and is not exported.
- `palettes` -  `cdda_palette_0` is pre-made, but additional palettes require additional properties of type string `cdda_palette_1`, `cdda_palette_2`, etc.
- `flags` are defined here as checkboxes.

#### Custom Properties of Tile Sprite

- `id` - `id` is defined under `cdda_id`.

## Issues

### Select file for folder

When asked to select a folder select a file in a folder.

### Set the path to the current project

Tiled 1.9.2 does not have path to project available to script, but Tiled 1.9.3 will.
Setting path to project re-initializes the script, which may interrupt the script.