# aiworld

A small 2D top-down village prototype for the aiworld simulation.

## Current prototype

Open [the live source](index.html) in a browser, or enable GitHub Pages for this repository and open the published site.

The current map includes:
- A hand-built 24 × 18 tile village.
- Grass, paths, water, trees, houses, a café and small decorative details.
- Walkable-tile checks and obstacle blocking.
- Grid-based breadth-first pathfinding.
- Five placeholder residents with smooth movement.
- Tap/click a resident to select them, then tap/click a walkable tile to give them a destination.
- A small browser API for connecting a future AI decision system.

## Important: AI is not connected yet

The five residents currently use simple test wandering so we can test the map and movement layer first. They are not thinking, talking or making independent decisions yet. The AI will later choose intentions and destinations; this world layer will validate the destination and move the resident.

## Future integration API

The page exposes a small API at `window.aiworldMap`:

- `getResidents()` — returns resident IDs, names and positions.
- `setDestination(id, x, y)` — asks the movement layer to route a resident to a tile.
- `getMap()` — returns a copy of the tile grid.
- `isWalkable(x, y)` — checks whether a tile can be entered.

Coordinates are tile coordinates, not pixel coordinates.

## Design research

We studied public projects for general engineering ideas, then wrote this prototype ourselves:

- [Phaser Adventure Engine](https://github.com/jacopofar/phaser-adventure-engine) — useful ideas around Tiled map loading, separating map objects/actors from rendering, and path-based events. Its repository describes its code as MIT licensed; its demo assets have separate credits.
- [Grid Engine](https://github.com/Annoraaq/grid-engine) — useful ideas for grid movement, collision checks and pathfinding. It is Apache-2.0 licensed.
- [Tilemap Town](https://github.com/NovaSquirrel/TilemapTown) — useful reference for a top-down tile world and separating a client from a world/server protocol. It is GPL-3.0; no Tilemap Town code or assets are copied here.
- [Phaser tilemap guide](https://phaser.io/oss/docs/phaser/concepts/tilemaps) — explains tile layers and collision properties.

We did not copy code or artwork from those projects into this prototype. The map artwork is drawn with simple shapes in our own canvas code.

## Next steps

1. Move the map layout into a separate data file.
2. Add proper animated resident sprites and directional walking.
3. Add collision-aware movement around other residents and moving objects.
4. Connect AI-selected destinations and conversations.
5. Save world state so the same village can continue between visits.
