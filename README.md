# rook-tilemaps

Load maps from [Tiled](https://www.mapeditor.org) and [LDtk](https://ldtk.io) into plain data. Written in plain [Rook](https://github.com/Fanorisky/RookLang), so a server can read the same maps as the game.

```sh
rook add registry:tilemaps@1.0.0
```

```rook
import tilemaps

fn main() {
    let source = "{\"width\":2,\"height\":1,\"tilewidth\":16,\"tileheight\":16,\"tilesets\":[],\"layers\":[" +
        "{\"type\":\"tilelayer\",\"name\":\"ground\",\"width\":2,\"height\":1,\"data\":[3,0]}," +
        "{\"type\":\"objectgroup\",\"name\":\"things\",\"objects\":[{\"id\":1,\"type\":\"spawn\",\"x\":8,\"y\":8,\"point\":true}]}]}"
    match tilemaps.parseTiled(source) {
        Err(error) => print(error)
        Ok(map) => {
            print(map.layers[0].at(0, 0))
            for spawn in map.entities("spawn") { print("${spawn.x}, ${spawn.y}") }
        }
    }
}
```

In a Castrel game, read the file with `assets.readText` and pass the cells to a tile layer.

```text
let tileset = map.tilesets[0]
let ground = tiles.TileLayer(tiles.TileSet(texture(tileset.image), 16, 16), map.width, map.height)
ground.load(map.layers[0].using(tileset))
```

| Function | Result |
| --- | --- |
| `parseTiled(text)` | `core.Result<Map, String>` from a `.tmj` or `.json` map |
| `parseLdtk(text)` | `core.Result<Project, String>` with one `Map` per level |

| Member of `Map` | Contents |
| --- | --- |
| `width`, `height`, `tileWidth`, `tileHeight` | Size in tiles, and of a tile in pixels |
| `layers`, `layer(name)` | Tile layers from back to front. A `TileLayer` has `cells`, `flips`, `at(x, y)` and `using(tileset)` |
| `entityLayers`, `entities(kind)` | Objects of Tiled and entities of LDtk |
| `tilesets`, `tileset(id)`, `tileProperties(id)` | Images and the properties of tiles |
| `properties` | Custom values, read with `text`, `integer`, `number` and `flag` |
| `missing()`, `addTileset(source, text)` | Tileset files that the map refers to |

## Tiled

- Groups are flattened, and infinite maps become one layer with an offset.
- Save maps and tilesets as JSON. Choose CSV or uncompressed Base64 as the tile layer format.
- Tilesets can be embedded in the map. Load external ones (`.tsj`) by hand:

```text
for source in map.missing() { map.addTileset(source, assets.readText(source)) }
```

- Object templates and compressed layers return an error. Image layers are skipped.

## LDtk

- Keep all levels in one file.
- An IntGrid layer adds an invisible layer named `NAME.values` with the numbers from the editor. Use it for collisions.
- Auto layers can stack several tiles in one cell. Those become several layers with the same name.
- The position of an entity is its top left corner.
