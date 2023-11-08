# Update currently in progress
# Attack

## Description

`Attack` is an abstract class that defines the framework and common functionality for different types of attacks within the game. This class holds the shared properties and methods required for a basic attack and is intended to be subclassed to create specific attacks with unique behaviors.

## Properties

- `Name`: An abstract string property to hold the name of the attack. It must be overridden in subclasses.
- `range`: An integer representing the range of the attack.
- `hitChance`: An integer representing the chance to hit the target.
- `critChance`: An integer representing the chance to deal a critical hit.
- `damage`: An integer representing the base damage of the attack.
- `critMulti`: An integer representing the multiplier for critical damage.
- `costAP`: An integer representing the action points required to perform the attack.

## Methods

- `Target(BaseUnit attacker)`: An abstract method that defines how the target is determined. Must be implemented in subclasses.
- `Execute()`: An abstract method that executes the attack. Must be implemented in subclasses.
- `HighlightAttacks(List<Tile> list)`: A method that highlights tiles where an attack can be executed.
- `UseAP(BaseUnit attacker)`: A method that decreases the attacker's action points by the attack's AP cost.

## Derived Classes

### AttackExample

An example implementation of an `Attack` that logs the usage of the attack to the debug console.

#### Methods

- `Target(BaseUnit attacker)`: Specifies the target for the "AttackExample".
- `Execute()`: Executes the "AttackExample" attack logic.

### Spear

A concrete subclass of `Attack` that represents a spear attack.

#### Constructor

Initializes the `Spear` attack with predefined values for range, hit chance, critical chance, damage, critical multiplier, and AP cost.

#### Methods

- `Target(BaseUnit attacker)`: Determines the target based on the attacker's position or other mechanics, highlights the attackable tiles, and sets the current attack and attacker in `AttackManager`.
- `Execute()`: Executes the spear attack, calculating hit success and damage dealt, and modifying the target's health accordingly.

## Notes

- Other attack classes should follow the same structure as `Spear`, overriding the `Target` and `Execute` methods with attack-specific logic.
- The `AttackManager` class appears to play a central role in coordinating attacks, determining hit success, damage calculation, and maintaining references to the current attack and attacker.