### `BaseUnit` Class Documentation

The `BaseUnit` class represents a fundamental entity in the game, encompassing all stats and behaviors common to units. It is designed to be extendable and is integrated with Unity's MonoBehaviour to allow for easy use within the Unity Editor.

#### Fields and Properties

- `UnitName`: The name of the unit.
- `OccupiedTile`: Reference to the tile that the unit currently occupies.
- `Faction`: The faction to which the unit belongs.
- `TakenActions`: Flag indicating whether the unit has taken its actions.
- `AvailableAttacks`: List of available attacks that the unit can perform.
- `MaxStatValue`: (constant) The maximum value any stat can have.
- `MinStatValue`: (constant) The minimum value any stat can have.
- `BaseMovement`, `BaseHealth`, etc.: Serialized fields representing the base stats of the unit at its current level. They are set in the Unity Editor for playtesting and balancing.
- `CurrentMovement`, `CurrentHealth`, etc.: Properties representing the current stats of the unit. These are private and can only be modified through the provided methods.

#### Events

- `OnHealthChanged`: Invoked when the unit's health changes.
- `OnStatsChanged`: Invoked when any of the unit's stats change.

#### Methods

- `ResetCurrentStats()`: Resets the current stats to the base stats.
- `ModifyMovement(int amount)`, `ModifyHealth(int amount)`, etc.: Methods to modify the unit's stats. These ensure that the unit's stats remain within defined limits and invoke the appropriate events when changes occur.
- `InitializeBaseStats(int movement, int health, int psyche, int strength, int ego, int grit, int resilience, int accuracy, int evasion, int ap)`: A private helper method to initialize the base stats of the unit. It's not currently being called but can be utilized for initializing stats programmatically or through data-driven methods.

#### Usage

To use the `BaseUnit`, attach it to a GameObject in your Unity scene. Set the base stats in the Unity Editor or by calling `InitializeBaseStats()` from another script during the setup phase of your game.

Modify stats during gameplay using the `ModifyX` methods, where `X` is the name of the stat. For example, to increase health, call `ModifyHealth(amount)`. Listeners can be added to `OnHealthChanged` and `OnStatsChanged` to perform additional logic whenever these stats change, such as updating UI elements or triggering game events.

#### Notes

- While the `BaseUnit` class itself is complete, it does not contain any Unity `MonoBehaviour` event methods like `Start` or `Update`. Integration into the game's update cycle is needed to make use of the functionality provided.
- The event system provided in this class is very simple. Depending on the needs of the game, you may need a more complex event system or message bus to handle various interactions between units and the game state.
- Exception handling is not currently implemented. Depending on how the rest of the game is structured, you might want to add try/catch blocks or other error handling mechanisms, especially around stat modification and event invocation.

#### Extensibility

The `BaseUnit` class is designed to be the base class for all units in the game. Specific unit types should inherit from `BaseUnit` and add functionality specific to their behaviors and abilities.

---

This documentation should be placed in the same script file above the `BaseUnit` class definition for easy reference by anyone working with the code. Remember to keep it updated as the class evolves over time to reflect any changes or additions to the class functionality.