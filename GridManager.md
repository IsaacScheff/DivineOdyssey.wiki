# GridManager

The `GridManager` is a singleton class that is responsible for all grid-related operations in the game, including grid generation, tile management, and providing utility functions for other systems to interact with the grid.

## Singleton Pattern

This class uses the singleton pattern to ensure that only one instance of `GridManager` exists in the game, accessible via `GridManager.Instance`.

## Serialized Fields

- `_width`, `_height`: Dimensions for the grid.
- `_grassTile`, `_mountainTile`: Prefabs for the different types of tiles.
- `_cam`: A reference to the camera for setting its position.

## Public Members

- `StartTile`, `EndTile`: References to special tiles, likely for pathfinding or spawn points.
- `Tiles`: A dictionary that holds the active grid's tiles after generation.

## Methods

- `Awake()`: Assigns the singleton instance.
- `GenerateGrid()`: Initializes and lays out the grid based on the specified dimensions and tile types.
- `GetHeroSpawnTile()`: Finds and returns a spawn location for hero units.
- `GetEnemySpawnTile()`: Finds and returns a spawn location for enemy units.
- `GetTileAtPosition(Vector2 pos)`: Retrieves a tile at the given coordinates.
- `ClearPotentialMoves()`: Clears the highlight from all tiles that were marked as potential moves.
- `ClearPotentialAttacks()`: Clears the highlight from all tiles that were marked as potential attacks.
- `FindTargetableSquares(Tile attacker, int attackRange)`: Returns a list of tiles within attack range of a given attacker.

## Usage

Typically, `GridManager` is used by other manager classes or unit classes to interact with the game grid. The grid is generated at the start of the game, and spawn points for units are determined based on the generated grid.

Example of generating the grid:
```csharp
Dictionary<Vector2, Tile> grid = GridManager.Instance.GenerateGrid();
```

## Remarks

- The `GenerateGrid` method includes hardcoded camera positioning logic, which might be moved to a more appropriate place like a camera manager class.
- The singleton instance should be protected to prevent it from being overwritten unintentionally.
- The `GenerateGrid` method directly changes the game state, which might be better handled through an event or a callback to decouple this class from the `GameManager`.
- Consider using interfaces or a base class for the tiles if they share common functionality to improve code scalability and maintainability.
- Redundancy in `_tiles` and `Tiles` dictionaries needs clarification or consolidation to ensure they are not duplicating the same data.
- There are magic numbers and inline comments indicating places where the code could be parameterized or explained better for future understanding.

---

When updating the code later, we should consider:

- Decoupling the `GridManager` from other managers.
- Refactoring magic numbers into well-named constants or configurable fields.
- Clarifying the role of the `_tiles` and `Tiles` dictionaries.
- Improving camera control logic placement.
- Introducing tile interfaces or base classes.