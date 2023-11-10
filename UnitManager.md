# UnitManager

## Overview
The `UnitManager` class in Unity is responsible for managing units (heroes and enemies) in the game. It handles unit spawning, hero selection, and action point (AP) management.

## Fields and Properties
- `Instance`: Singleton instance of `UnitManager`.
- `_units`: A list of `ScriptableUnit` objects representing available unit types in the game.
- `OnHeroSelected`: An event that gets triggered when a hero is selected.
- `SelectedHero`: The currently selected hero unit.
- `HeroMoving`: A flag indicating whether the selected hero is currently moving.

## Methods

### Awake()
Initializes the Singleton instance and loads all units from resources.

### SetSelectedHero(BaseHero hero)
Sets the currently selected hero and triggers the `OnHeroSelected` event.

### UseAP(BaseUnit unit, int amount)
Decreases the action points of the given unit by the specified amount.

### SpawnHeroes()
Spawns a predefined number of hero units at random spawn tiles. Currently serves as a placeholder for future development.

### SpawnEnemies()
Spawns a predefined number of enemy units at random spawn tiles, similar to `SpawnHeroes`.

### GetRandomUnit<T>(Faction faction)
Generic method to get a random unit of a specified faction.

## Usage
`UnitManager` should be attached to a GameObject in the Unity scene and is used to manage unit-related functionalities, including spawning and selecting units.