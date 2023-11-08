The `TurnManager` class is in its initial stages of development and is intended to manage the turn-based logic of the game. Here's a brief documentation of what is written and plans on how to expand its functionality:

---

# TurnManager

## Description

The `TurnManager` class is designed to manage turns within a turn-based tactical RPG. It will handle the progression of turns, track end-of-turn effects, and manage action points for each unit.

## Singleton Pattern

- The class uses the singleton pattern to ensure a single instance is globally accessible through `TurnManager.Instance`.

## Members

- As of the provided version, there are no members besides the `Instance` variable.

## Methods

- `Awake()`: Initializes the singleton instance of the `TurnManager`.

## Planned Features

- Management of turn order for all units in the game.
- Tracking and applying end-of-turn effects or status changes.
- Carrying over action points from one turn to the next, if that's a game feature.
- Checking conditions for the end of the game or victory conditions at the end of each turn.

## Usage

Once fully implemented, `TurnManager` will be called to switch between players' turns and execute any turn-related logic, such as resetting action points or applying turn-based effects.

## Suggestions for Improvement

- **Turn Queue**: Implement a system to track the order of units' turns, potentially using a queue or priority queue based on speed stats or initiative.
- **Turn Events**: Create events for the start and end of each turn to trigger turn-based abilities or effects.
- **AP Management**: Write methods to handle the accumulation and expenditure of action points for units each turn.
- **Effect Tracking**: Develop a system to manage temporary effects, buffs, debuffs, and cooldowns that tick down each turn.
- **Game State Monitoring**: Implement methods to check for win/lose conditions at the end of each turn.
- **Integration with Other Managers**: Ensure that `TurnManager` interacts properly with `UnitManager`, `GridManager`, and `MenuManager` to coordinate game state changes.