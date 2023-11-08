# GameManager

The `GameManager` is a singleton class responsible for the overarching game state management in the game. It controls the high-level transitions between different states of the game, such as initializing the game grid, spawning heroes and enemies, and managing turns.

## Singleton Pattern

This class implements the singleton pattern to ensure that there is only one instance of the `GameManager` in the game at any given time, accessible globally via `GameManager.Instance`.

## Public Members

- `Instance`: Static reference to the single instance of the `GameManager`.
- `GameState`: The current state of the game, managed as an enumeration.

## Methods

- `Awake()`: Initializes the singleton instance.
- `Start()`: Triggers at the start of the game to set the initial game state to generate the grid.
- `ChangeState(GameState newState)`: Changes the game's state to the provided `newState` and triggers the corresponding actions.

## GameState Enumeration

Defines the possible states of the game:
- `GenerateGrid`: The state where the game grid is generated.
- `SpawnHeroes`: The state where hero units are spawned on the grid.
- `SpawnEnemies`: The state where enemy units are spawned on the grid.
- `HeroesTurn`: The state representing the heroes' turn to act.
- `EnemiesTurn`: The state representing the enemies' turn to act.

## Implementation Details

- The `ChangeState` method uses a `switch` statement to transition between different states. Each state is responsible for calling the respective methods from other managers like `GridManager` and `UnitManager`.
- The `GenerateGrid` state initializes the grid and caches the neighbors for each tile.
- The `SpawnHeroes` and `SpawnEnemies` states are responsible for spawning units on the grid through the `UnitManager`.
- The `HeroesTurn` and `EnemiesTurn` states are currently placeholders for future turn-based logic.
- An `ArgumentOutOfRangeException` is thrown if an undefined state is passed to `ChangeState`, which acts as a safety check against invalid states.

## Usage

The `GameManager` is typically attached to a persistent GameObject that exists for the duration of the game scene. It is accessed by other components to transition the game between different states.

Example of changing the state to spawn heroes:
```csharp
GameManager.Instance.ChangeState(GameState.SpawnHeroes);
```

## Remarks

- It is critical that the `GameManager` is not duplicated; hence, the use of the singleton pattern ensures its unique presence.
- Other managers like `GridManager` and `UnitManager` must be initialized and ready before `GameManager` calls their methods during state changes.
- Future developments may include additional states and the corresponding logic for `HeroesTurn` and `EnemiesTurn` phases.

---