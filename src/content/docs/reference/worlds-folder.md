---
title: Maps
description: How maps and map configuration are stored in MongoDB, and the folder layout for local file-based maps.
---

## Stored maps (production)

Maps are stored in the `bluedragon` MongoDB database in the [Polar](https://github.com/hollow-cube/polar) format.
Each map has a document in two collections:

- `mapConfig`: One document per map. The document `_id` is the map ID, and `world` contains the map configuration
  (`name`, `author`, `description`, `games`, `spawnpoints`, `additionalLocations`, etc.).
- `mapData`: One document per map with world data. The document `_id` matches the map ID, and `data` is binary Polar
  world data. Maps without a `mapData` document load as empty worlds.

Puffin serves map data to game servers over HTTP and returns map metadata to the queue and lobby over gRPC.

## File-based maps (local development)

When running without Puffin (the local development environment), maps are loaded from a local `worlds`
folder instead. In the [Quickstart](/intro/quickstart) project, `./gradlew runDev` starts the server with
`run` as its working directory, so maps go in `run/worlds/`:

```text
Quickstart/
  run/
    worlds/
      ...
```

The expected layout under `worlds/` is:

```text
worlds/
  <game_name>/
    <map_id>/
      config.yml
      world.polar
    <other_map_id>/
      config.yml
      world.polar
  <other_game_name>/
    ...
```

- The top-level folder is the game directory (for example `Lobby`, `SkyWars`, or `WackyMaze`). In the Quickstart
  project, the map used for the default `Lobby` game at startup goes under `run/worlds/Lobby/`.
- The leaf directory name is the map ID. This is also the `_id` used when the map is stored in MongoDB.
- `config.yml` contains the map configuration in the same schema as a MongoDB `mapConfig` document, with map-specific
  entries under the `world` key:

  ```yaml
  world:
    name: Tower
    author: BlueDragon Build Team
    description: A SkyWars map.
    games:
      - name: SkyWars
    spawnpoints:
      - "0.5, 65, 0.5, 0, 0"
  ```

- `world.polar` is the Polar world file to load. It is exposed to the server as a `file://.../world.polar` URL. Maps
  that are generated procedurally or only need configuration can omit `world.polar`; missing files load as empty
  worlds.
