# UnitManager

## Description

The `UnitManager` is a singleton class responsible for handling unit-specific operations such as spawning heroes and enemies, selecting heroes, and displaying potential moves on the grid.

## Singleton Pattern

The class follows the singleton pattern with a public static instance accessible via `UnitManager.Instance`.

## Members

- `_units`: A private list of all `ScriptableUnit` objects loaded from resources, representing possible unit types.
- `SelectedHero`: The currently selected `BaseHero` object.
- `HeroMoving`: A boolean flag indicating whether a hero is currently moving.

## Methods

- `Awake()`: Initializes the singleton instance and loads all `ScriptableUnit` objects.
- `SpawnHeroes()`: Spawns hero units at the start of the game or when called. Currently uses random placement, intended to be replaced with set positions.
- `SpawnEnemies()`: Spawns enemy units. Similar to `SpawnHeroes` in functionality.
- `GetRandomUnit<T>(Faction faction)`: Returns a random unit prefab filtered by faction.
- `SetSelectedHero(BaseHero hero)`: Sets the currently selected hero and updates the UI accordingly.
- `ShowMoves(Tile startTile, int moves)`: Calculates and highlights all possible moves from the `startTile` based on the number of `moves` allowed.

## Usage

`UnitManager` is typically used by other systems that need to interact with units, such as the `GameManager` to spawn units, or input systems to select units and display possible moves.

## Suggestions for Improvement

- Resources loading within `Awake` could lead to performance issues; consider lazy-loading or pre-loading during a loading screen.
- Replace hard-coded values, such as the number of units to spawn, with configurable fields or data-driven settings.
- It may be beneficial to create a more robust unit management system that can handle more complex scenarios, such as multiple units and different unit types.
- Decoupling the spawning logic and game state changes could lead to a more modular and testable codebase.
- Ensure that the `SpawnHeroes` and `SpawnEnemies` functions will handle different encounter setups gracefully.
- Consider implementing an event-driven system for state changes to avoid direct calls to `GameManager`, promoting low coupling.