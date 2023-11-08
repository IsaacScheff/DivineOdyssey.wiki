# Attack.cs Documentation

## Overview
`Attack` is an abstract base class representing a combat action in the game. It defines the framework for all specific attack types and handles the execution of these attacks, including calculating damage and applying it to the defender.

## Properties
Each attack has the following abstract properties which are to be implemented by derived classes:
- `Name`: The name of the attack.
- `Range`: How far the attack can reach.
- `HitChance`: The base chance of the attack to hit the target.
- `CritChance`: The chance of the attack to critically hit for additional damage.
- `Damage`: The base damage of the attack.
- `CritMultiplier`: The multiplier applied to the damage on a critical hit.
- `CostAP`: The action points required to execute the attack.

Public read-only properties provide access to these protected members from outside the class.

## Events
- `AttackExecuted`: An event that is raised when an attack is executed, passing an `AttackEventArgs` object which contains details about the attack execution, including the attacker, defender, damage dealt, whether it was a hit, and which attack was used.

## Methods
- `Target(BaseUnit attacker, GridManager gridManager)`: Abstract method to determine the valid targets for an attack based on the attacker's position and the range of the attack.
- `Execute(BaseUnit attacker, BaseUnit defender, AttackManager attackManager)`: Abstract method that executes the attack, applying damage to the defender if hit, and invokes the `AttackExecuted` event.
- `HighlightAttacks(List<Tile> list)`: Highlights the tiles that can be attacked. This method is marked for future relocation during the GridManager rework.
- `UseAP(BaseUnit attacker)`: Deducts the cost in action points for executing the attack from the attacker. This method is also marked for future relocation during the UnitManager rework.

## Derived Classes
- `Spear`: An example concrete implementation of an `Attack`. It specifies the properties of a spear attack and provides the `Target` and `Execute` methods specific to this type of attack.

---

The inclusion of events adds a significant enhancement to your design, as you now have the ability to subscribe multiple listeners to attack events, which can be used to update the UI, trigger animations, log data, etc., without tightly coupling these systems to your combat logic.

As you continue to refactor and improve other parts of your code (like `GridManager` and `UnitManager`), you can further leverage events to streamline interactions between different game systems, reducing dependencies and making the codebase easier to maintain and extend.

Remember that when you move the `HighlightAttacks` and `UseAP` methods to their respective classes, you'll need to consider how they will interact with these events. For instance, you might raise an event when action points are used, so that the UI can update reactively, rather than being directly controlled by the `Attack` class.