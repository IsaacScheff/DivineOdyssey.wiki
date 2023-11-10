Certainly! Here's an updated documentation for your `MenuManager` class in markdown format:

---

# MenuManager Class Documentation

## Overview
The `MenuManager` class in Unity is responsible for managing various aspects of the game's user interface (UI). It handles the display and updates of UI elements like hero selection, tile information, and attack options.

## Fields and Properties
- `Instance`: A public static instance of `MenuManager` following the Singleton pattern.
- `_selectedHeroObject`, `_tileObject`, `_tileUnitObject`, `_tileUnitStats`, `_attackPreview`, `_actionMenu`, `_moveButton`, `_attackButton`, `_attackButtonPrefab`, `_cancelButton`, `_actionMenuAP`: Serialized GameObject fields representing different UI elements and buttons in the game.
- `_attackButtonList`: A list to keep track of active attack buttons.
- `_attackButtonPool`: A queue used for pooling attack button GameObjects to optimize performance.
- `_poolSize`: An integer specifying the size of the attack button pool.

## Methods

### Awake()
Initializes the Singleton instance and calls `InitializeAttackButtonPool` to set up the object pooling for attack buttons.

### InitializeAttackButtonPool()
Creates a specified number of attack button GameObjects and stores them in the pool for later use.

### Start()
Subscribes to the `OnHeroSelected` event from `UnitManager`.

### OnDestroy()
Unsubscribes from the `OnHeroSelected` event to prevent memory leaks.

### ShowTileInfo(Tile tile)
Displays information about the selected tile. Hides the tile info UI elements if no tile is selected.

### ShowSelectedHero(BaseHero hero)
Updates the UI to show information about the selected hero. Hides relevant UI elements if no hero is selected.

### ShowHeroActions(BaseHero hero)
Displays the action menu for the selected hero, including move and attack options.

### ShowHeroAttacks(BaseHero hero)
Dynamically creates attack buttons based on the available attacks of the selected hero, fetching buttons from the object pool.

### RemoveHeroAttackButtons()
Returns all attack buttons back to the pool, deactivating them and clearing the list.

### GetAttackButtonFromPool()
Fetches an attack button from the pool. Instantiates a new button if the pool is empty.

### ReturnAttackButtonToPool(GameObject button)
Returns an attack button to the pool, deactivating it.

### HideHeroActions()
Hides the action menu buttons.

### MoveClicked(BaseHero hero)
Called when the move button is clicked, triggering the move action for the selected hero.

### CancelClicked()
Called when the cancel button is clicked, canceling the current action and resetting the UI state.

### ShowAttackPreview(Attack attack, BaseUnit target)
Displays a preview of the selected attack, including potential damage and hit chances.

### RefreshAP(BaseHero hero)
Updates the action points (AP) display for the selected hero.

## Usage
`MenuManager` is attached to a GameObject in the Unity scene and is responsible for updating various UI components in response to game events and player interactions.