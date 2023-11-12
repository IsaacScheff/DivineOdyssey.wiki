# MenuManager 

#### Overview
`MenuManager` is a singleton class responsible for managing all UI-related functionalities in the game, including displaying hero actions, tile information, and attack previews. It also manages dynamic UI elements like attack buttons.

#### Properties
- `Instance`: Singleton instance of `MenuManager`.
- `_selectedHeroObject`, `_tileObject`, `_tileUnitObject`, `_tileUnitStats`, `_attackPreview`, `_actionMenu`, `_moveButton`, `_attackButton`, `_attackButtonPrefab`, `_cancelButton`, `_actionMenuAP`: Serialized fields for various UI components.
- `_attackButtonList`: List storing active attack buttons.
- `_attackButtonPool`: Queue for pooling attack buttons.
- `_poolSize`: Size of the attack button pool.
- `_previousSelectedHero`: Stores the previously selected hero for event unsubscription.

#### Methods
- `Awake()`: Initializes the singleton instance and calls `InitializeAttackButtonPool`.
- `InitializeAttackButtonPool()`: Creates a pool of attack buttons for reuse.
- `Start()`: Subscribes to `OnHeroSelected` event from `UnitManager`.
- `OnDestroy()`: Unsubscribes from events to prevent memory leaks.
- `ShowTileInfo(Tile tile)`: Displays information about the selected tile.
- `ShowSelectedHero(BaseHero hero)`: Displays the selected hero's information and subscribes to their AP change event.
- `ShowHeroActions(BaseHero hero)`: Displays action options for the selected hero.
- `OnHeroAPChanged()`: Updates the UI based on the selected hero's AP changes.
- `ShowHeroAttacks(BaseHero hero)`: Displays attack options for the selected hero, enabling or disabling buttons based on the hero's AP.
- `RemoveHeroAttackButtons()`: Clears the attack buttons from the UI.
- `GetAttackButtonFromPool()`: Retrieves an attack button from the pool or creates a new one if the pool is empty.
- `ReturnAttackButtonToPool(GameObject button)`: Returns an attack button to the pool.
- `HideHeroActions()`: Hides action buttons from the UI.
- `MoveClicked(BaseHero hero)`: Handles the event when the move button is clicked.
- `CancelClicked()`: Handles the event when the cancel button is clicked.
- `ShowAttackPreview(Attack attack, BaseUnit target)`: Displays a preview of the selected attack.
- `RefreshAP()`: Updates the AP display in the UI.

#### Event Subscription and Handling
- Subscribes to the `OnHeroSelected` event to update UI based on the selected hero.
- Subscribes to the `OnAPChanged` event of the selected hero to dynamically update the Move button's interactability.
- Unsubscribes from events in `OnDestroy` to prevent memory leaks.

#### Object Pooling
Implements an object pooling system for attack buttons to optimize performance. This system reduces the overhead of repeatedly instantiating and destroying objects during gameplay.