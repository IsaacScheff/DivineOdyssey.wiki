# ScriptableUnit

## Description

`ScriptableUnit` is a Unity-specific class derived from `ScriptableObject`, which allows for the creation of custom assets that can hold data. It is designed to represent a unit archetype or template within the game, storing data relevant to a particular faction and the prefab to be used for instantiating units of this type in the game world.

## Fields

- `Faction Faction`: An enum value representing the faction to which the unit belongs, such as Hero or Enemy.
- `BaseUnit UnitPrefab`: A reference to the prefab that should be instantiated for this unit. The prefab should be a GameObject with a `BaseUnit` component attached.

## Enum: Faction

A simple enumeration that defines the possible factions a unit can belong to. It currently contains two members:

- `Hero`: Represents the hero or player-aligned faction.
- `Enemy`: Represents the enemy or antagonist-aligned faction.

## Unity Editor Integration

- `[CreateAssetMenu(fileName = "New Unit", menuName = "Scriptable Unit")]`: This attribute allows Unity developers to create new instances of the `ScriptableUnit` directly from the Unity editor interface by adding an option to the "Assets/Create" menu. This facilitates easy creation and management of unit data within the editor.

## Usage

A `ScriptableUnit` is typically used in Unity to define different unit types through the editor rather than hardcoding them. For instance, different characters, enemies, or NPCs can be created with their own prefabs and faction alignments. This data is then utilized by other systems within the game to instantiate and manage units dynamically during gameplay.

## Notes

- The `ScriptableUnit` class is part of the broader Unity architecture that separates data (such as unit configurations) from logic, allowing for a more flexible and data-driven game design approach.
- The use of `ScriptableObject` for units is a common pattern in Unity, especially for games that feature a wide range of unit types and configurations.
- When working with `ScriptableObjects` like `ScriptableUnit`, developers should be aware of the importance of saving the created assets and managing references to these assets in other parts of the game.

## Unity Editor Configurations

When configuring a `ScriptableUnit` in the Unity Editor:

1. Developers will create a new instance of `ScriptableUnit` through the Assets menu.
2. They will assign the unit's faction by selecting either `Hero` or `Enemy` from the Faction dropdown in the inspector.
3. They will drag and drop the appropriate `BaseUnit` prefab onto the UnitPrefab field in the inspector to set the prefab that represents the unit in-game.