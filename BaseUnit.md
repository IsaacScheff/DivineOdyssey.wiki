# BaseUnit

## Description

`BaseUnit` is a MonoBehaviour class in Unity, serving as a base class for game units. It holds essential data and functionality that all units in the game share, including stats, faction alignment, and occupied tiles. The class also manages the unit's abilities to perform attacks and modify its stats.

## Fields

- `string UnitName`: The name of the unit.
- `Tile OccupiedTile`: A reference to the Tile object that the unit currently occupies.
- `Faction Faction`: The faction to which the unit belongs, utilizing the `Faction` enum.
- `bool TakenActions`: A flag indicating whether the unit has already taken actions this turn.
- `List<Attack> AvailableAttacks`: A list of `Attack` objects that represent the attacks this unit can perform.

### Base Stats (Private)

- `int _baseMovement`, `int _baseHealth`, `int _basePsyche`, etc.: These fields hold the base stats for the unit, such as movement, health, psyche, strength, ego, grit, resilience, accuracy, evasion, and action points (AP).

### Current Stats (Serialized Private with Public Accessors)

- These fields hold the current stats of the unit, mirroring the base stats fields but allowing for modification during gameplay (e.g., `_currentHealth`, `_currentStrength`).
- Each current stat field has a public getter for external access without a setter, enforcing encapsulation and control over stat modifications.

## Methods

- `void ModifyMovement(int amount)`, `void ModifyHealth(int amount)`, etc.: These methods allow for the modification of the unit's stats, ensuring values remain within valid ranges (0 to a max, using `Mathf.Clamp`). This approach to modifying stats is chosen over a more generic method to improve code readability and reduce the potential for errors.

## Usage

Instances of `BaseUnit` or its subclasses are attached to unit GameObjects in the game. The class provides methods to change unit stats, check and update the unit's actions, and handle interactions with other units and the game board.

## Notes

- The commented-out `PerformAttack` method suggests a design where attacks could be performed by name, but this functionality appears to be disabled or deprecated.
- The class intentionally avoids a generic `ModifyStat` method for the sake of clearer, more understandable method calls.
- The action points (AP) are capped at twice the base value, likely to prevent unlimited accumulation of AP.

## Unity Editor Configurations

In the Unity Editor, instances of `BaseUnit` can be configured by:

- Assigning a unique `UnitName`.
- Setting the `OccupiedTile` to link the unit with a position on the game map.
- Choosing the unit's `Faction` from the defined enum values.
- Adding `Attack` objects to the `AvailableAttacks` list to define what attacks the unit can perform.

Note: The current stat fields are serialized but private, so they would be visible but not editable directly in the inspector. Modifications to these stats should be made through the provided methods or through initialization processes in scripts.