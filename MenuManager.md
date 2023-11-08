# MenuManager

## Description

The `MenuManager` is a singleton class responsible for handling UI elements related to unit actions, tile information, attack previews, and action menus in a tactical RPG game. It updates and controls various on-screen elements to reflect the current game state.

## Singleton Pattern

- The class follows the singleton pattern with a public static instance accessible via `MenuManager.Instance`.

## Members

- `_selectedHeroObject`: GameObject representing the UI element for the selected hero.
- `_tileObject`: GameObject for displaying information about the currently selected tile.
- `_tileUnitObject`: GameObject for showing details of the unit on the selected tile.
- `_tileUnitStats`: GameObject for displaying the statistics of the unit on the selected tile.
- `_attackPreview`: GameObject for showing a preview of the potential attack's effects.
- `_actionMenu`: GameObject for the menu displaying possible actions for a unit.
- `_moveButton`: Button for initiating a move action.
- `_attackButton`: Button for opening the attack options.
- `_attackButtonPrefab`: Prefab used for generating attack buttons dynamically.
- `_cancelButton`: Button for canceling the current action.
- `_actionMenuAP`: GameObject for displaying the action points in the action menu.
- `_attackButtonList`: A list for storing instances of dynamically created attack buttons.

## Methods

- `Awake()`: Sets up the singleton instance.
- `ShowTileInfo(Tile tile)`: Displays information about a tile and any occupying unit.
- `ShowSelectedHero(BaseHero hero)`: Updates the UI to show the selected hero's information.
- `ShowHeroActions(BaseHero hero)`: Displays the possible actions for a selected hero.
- `ShowHeroAttacks(BaseHero hero)`: Generates and shows buttons for each attack available to the hero.
- `RemoveHeroAttackButtons()`: Destroys the attack buttons from the UI.
- `HideHeroActions()`: Hides the action buttons from the UI.
- `MoveClicked(BaseHero hero)`: Initiates the process to show possible moves for the hero.
- `CancelClicked()`: Resets UI elements and clears potential actions.
- `ShowAttackPreview(Attack attack, BaseUnit target)`: Displays a preview of the selected attack against a target.
- `RefreshAP(BaseHero hero)`: Updates the display of the hero's available action points.

## Usage

The `MenuManager` should be used to control all UI related functionalities, such as showing or hiding menus, updating action points, and displaying unit and tile information.

## Suggestions for Improvement

- Singleton usage: Evaluate if the singleton pattern is necessary for UI management. Consider using events or a UI controller system that's not based on a singleton.
- Dynamic UI Elements: Instead of creating and destroying GameObjects, consider pooling for the attack buttons to improve performance.
- Event Subscriptions: Ensure that you unsubscribe from button events to prevent memory leaks and unintended behavior.
- Separation of Concerns: Consider breaking down the `MenuManager` into more focused managers like `HUDManager`, `ActionMenuManager`, etc., to keep the classes small and focused.
- Use of GetComponent: Cache references to components to avoid frequent calls to `GetComponent`, which is an expensive operation.
- Consistent UI Update: Ensure that the UI elements are updated consistently and accurately reflect the state of the game.
- Button Activation/Deactivation: Manage the button states more dynamically to better reflect the available actions for the player.