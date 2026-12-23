# Island Generator

Procedural 3D islands in Unity 6, inspired by the islands of One Piece.

**[Open the live demo](https://hritvik16.github.io/OP_Worlds/)**

- [`IslandShapeGenerator.cs`](Assets/Scripts/IslandShapeGenerator.cs): six outline masks (circle, crescent, donut, archipelago, warped and irregular)
- [`IslandHeightmapGenerator.cs`](Assets/Scripts/IslandHeightmapGenerator.cs): layered Perlin noise, plus beach and cliff maps
- [`IslandMeshGenerator.cs`](Assets/Scripts/IslandMeshGenerator.cs): turns the heightmap into a mesh

The demo in [`docs/`](docs) is a JavaScript port that uses Three.js.
