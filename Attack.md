# Attack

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

```csharp
public class Spear : Attack {
    // Properties for encapsulation
    protected override int Range => 1;
    protected override int HitChance => 80;
    protected override int CritChance => 7;
    protected override int Damage => 10;
    protected override int CritMultiplier => 2;
    protected override int CostAP => 1;
    
    public override string Name => "Spear";
    
    public override void Target(BaseUnit attacker, GridManager gridManager) {
        UnityEngine.Debug.Log($"{attacker} used spear");
        List<Tile> tileList = gridManager.FindTargetableSquares(attacker.OccupiedTile, Range);
        HighlightAttacks(tileList); //this will be moved during the GridManager re-work
        AttackManager.Instance.CurrentAttack = this;
        AttackManager.Instance.Attacker = attacker;
    }

    public override void Execute(BaseUnit attacker, BaseUnit defender, AttackManager attackManager) {
        if(defender == null) {
            attackManager.ClearAttack();
            return;
        }
        bool isHit = attackManager.RollAttack(HitChance);
        int damageDealt = 0;

        if(isHit) {
            damageDealt = attackManager.RollDamage(Damage, attacker.CurrentStrength, defender.CurrentGrit, CritChance, CritMultiplier);
            attackManager.Target.OccupiedUnit.ModifyHealth(-1 * damageDealt);
            UnityEngine.Debug.Log($"Spear hit for {damageDealt} damage");
        } else {
            //this else will be removed when listener added to Menu/UI Manager
            UnityEngine.Debug.Log("Spear missed");
        }

        UseAP(attackManager.Attacker); //this will be moved during the UnitManager re-work
        // Raise the event with the results of the attack
        OnAttackExecuted(new AttackEventArgs {
            Attacker = attacker,
            Defender = defender,
            DamageDealt = damageDealt,
            IsHit = isHit,
            Attack = this 
        });
    }
}