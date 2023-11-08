# AttackManager

## Overview
The `AttackManager` class is a core component in the combat system of the game. It handles the logic for initiating and managing attacks between units. This class uses the Singleton pattern to ensure that only one instance of the manager exists within the game at any time.

## Public Properties

- `Target`: The `Tile` that is currently targeted for the attack.
- `CurrentAttack`: The `Attack` that is currently being executed.
- `Attacker`: The `BaseUnit` that is currently performing the attack.

## Methods

- `Awake()`: Ensures that only one instance of `AttackManager` exists in the game. If another instance is found, it is destroyed.
- `OnDestroy()`: Unsubscribes from the current attack's `AttackExecuted` event when the `AttackManager` is destroyed, to prevent memory leaks.
- `ClearAttack()`: Clears the current attack, target, and attacker, resetting the `AttackManager`'s state.
- `RollAttack(int hitChance)`: Rolls to determine if an attack hits based on the provided hit chance. Returns `true` if the roll is successful.
- `RollDamage(int attackDamage, int attackStat, int defenseStat, int critChance, int critMultiplier)`: Calculates the damage of an attack based on attack parameters and a critical hit roll.

## Events

- `AttackExecuted`: An event that is triggered when an attack is executed. It is used to clear the current attack state.

## Usage

The `AttackManager` is used to manage the flow of combat in the game. It holds references to the units involved in an attack and the specific attack that is being performed. Once an attack is executed and the `AttackExecuted` event is triggered, it cleans up by calling `ClearAttack`.

## Notes

- The `AttackManager` requires careful management of event subscriptions to prevent memory leaks. Always unsubscribe from events when they are no longer needed.
- The `RollAttack` and `RollDamage` methods are currently simple but may need to be expanded to account for more complex combat mechanics such as accuracy and evasion.

## Example

To initiate an attack with the `AttackManager`, you might use the following code snippet:

```csharp
// Assuming you have references to attacker, attack, and target
AttackManager.Instance.Attacker = attacker;
AttackManager.Instance.CurrentAttack = attack;
AttackManager.Instance.Target = targetTile;

// Execute the attack
bool hit = AttackManager.Instance.RollAttack(attack.HitChance);
int damage = 0;
if (hit) {
    damage = AttackManager.Instance.RollDamage(attack.Damage, attacker.AttackStat, target.DefenseStat, attack.CritChance, attack.CritMultiplier);
    // Apply damage to the target
}
