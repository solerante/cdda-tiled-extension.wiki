## Start Here

### How to start
1. Set the path to the current project
2. Import a tileset
3. Import a map or make an empty map
4. Edit map using tiles, objects, and properties
5. Export map as cdda map

===========================

- Select a file in a folder when asked to select a folder.
1. Set the path to the current project
   - Tiled 1.9.2 does not have path to project available to script, but Tiled 1.9.3 will.
   - Setting path to project re-initializes the script

=====

## Menu Actions

### Import CDDA Tileset

#### File > Import CDDA Tileset

Import tilesets installed in CDDA folder by folder path.

- Takes a bit of time. Tiled is frozen while processing import.

### Import CDDA Map

#### File > Import CDDA Map

Import a CDDA map by its path, based on imported tileset. Must have imported tileset.

- Takes a bit of time.

![import_map_gif](https://user-images.githubusercontent.com/30750303/204941807-4ee6b6a9-04de-434b-a59f-5fce4227b24e.gif)

### Export for CDDA

#### File > Export As... > CDDA map format

Export the current map as a json for CDDA.

- Furniture and Terrain (items, monsters, and other entities not quite)
- Map must be open in Tiled

![export_results_gif](https://user-images.githubusercontent.com/30750303/204944489-12d2614f-b4ee-4ba4-b2d9-94125654eff7.gif)

### Find CDDA Tile 

#### Edit > Find CDDA Tile (ctrl+f)

Jump to tile with CDDA id, such as "t_floor".

### Add Sprite to Favorites

#### Edit > Add Sprite to Favorites (ctrl+shift+f)

Copy selected tile to 'Favorites' tileset for easy access.

![favorites_gif](https://user-images.githubusercontent.com/30750303/204942932-95a60534-a871-48fd-8b77-e38d1ede9c21.gif)

### Change Project Path

#### File > Change Project Path

Change path to project as seen by CDDA extension (project path is not yet accessible to API)

### Change Path to CDDA

#### File > Change Path to CDDA

Change path to CDDA as seen by CDDA extension.