# AttackManager

## Description

The `AttackManager` is a singleton class that facilitates the attack process between units. It stores references to the current attack, the attacker, and the target.

## Singleton Pattern

The class uses a singleton pattern with a public static instance accessible via `AttackManager.Instance`.

## Members

- `_target`: A private `Tile` which is the target of the current attack.
- `_currentAttack`: A private `Attack` which is the attack being executed.
- `_attacker`: A private `BaseUnit` which is the unit performing the attack.

## Properties

- `Target`: Public access to the target `Tile`.
- `CurrentAttack`: Public access to the current `Attack`.
- `Attacker`: Public access to the attacking `BaseUnit`.

## Methods

- `Awake()`: Initializes the singleton instance.
- `GetAttack(string name)`: Retrieves an `Attack` object by name from a static dictionary.
- `ClearAttack()`: Clears the current attack information after an attack is completed.
- `RollAttack(int hitChance)`: Determines if an attack hits based on hit chance.
- `RollDamage(int attackDamage, int attackStat, int defenseStat, int critChance, int critMultiplier)`: Calculates the damage dealt by an attack, including critical hits.

## Usage

The `AttackManager` is used during combat to manage and execute attacks between units.

## Suggestions for Improvement

- Consider removing the static RNG (`rng`) in favor of Unity's own random number generator for consistency and potential future networking compatibility.
- Move attack-related logic (hit chance, damage calculation) into the `Attack` class or another strategy pattern implementation to separate concerns.
- Refactor the static dictionary of attacks to a more dynamic system, potentially allowing for data-driven attack definitions (e.g., from scriptable objects).
- Evaluate whether the singleton pattern is necessary or if the attack logic could be component-based and localized to the units or another system.
- Implement more sophisticated combat formulas that take into account various RPG elements like buffs, debuffs, weapon types, etc.
- Consider creating a more detailed combat log system to track and debug attack calculations and outcomes.