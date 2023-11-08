# Alistar

## Description

`Alistar` is a class that extends `BaseHero`, which means it represents a specific hero character within the game. It overrides the `Start` method to initialize the hero's available attacks.

## Unity Methods

- `private void Start()`: This overridden method is called before the first frame update when the script instance is enabled. It is responsible for initializing `Alistar`'s `AvailableAttacks` list and adding specific `Attack` instances to it, namely `AttackExample` and `Spear`.

## Usage

`Alistar` is designed to be attached to a hero character GameObject, named Alistar in the game. At the start of the game or when the character is instantiated, `Alistar`'s attack list is initialized and populated with instances of available attacks that this hero can perform.

## Notes

- The `Start` method contains a null check for `AvailableAttacks`. This is a common practice to ensure that a collection is instantiated before adding elements to it.
- The instantiation of `Attack` objects directly within the `Start` method suggests that `Alistar` starts with these attacks by default. If the game design requires that attacks can be changed or upgraded, this approach may need to be modified to accommodate such flexibility.
- For `DemonFighter`, as per your note, since the `Start` and `Update` methods are empty, they can be removed to clean up the code unless you plan to add specific logic to them later.