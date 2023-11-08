# GrassTile

## Description

`GrassTile` is a concrete subclass of `Tile` that represents grassy terrain in the game. It contains additional functionality specific to grass tiles, such as alternating color patterns.

## Properties

- `_baseColor`: The primary color of the grass tile.
- `_offsetColor`: The alternate color used to create a checkerboard effect on the grid.

## Methods

- `Init(int x, int y)`: Overrides the `Tile` class's `Init` method to set the color of the grass tile based on its position in the grid to create a checkerboard pattern.

## Unity Editor Configurations

No special notes or configurations are provided for `GrassTile` in the Unity editor. Colors for `_baseColor` and `_offsetColor` should be set in the Unity editor to visually distinguish these tiles on the grid.