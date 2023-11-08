# Pathfinding

## Description

The `Pathfinding` class provides static methods to find a path between two tiles in a grid-based system using an algorithm similar to A*. This utility class does not maintain state and is used to calculate a list of tiles representing a path from a starting tile (`startNode`) to a target tile (`targetNode`).

## Methods

### FindPath

Calculates and returns a path from the start node to the target node as a list of `Tile` objects.

#### Arguments

- `startNode` (Tile): The starting tile of the path.
- `targetNode` (Tile): The end tile of the path.

#### Returns

- `List<Tile>`: The list of tiles representing the path from start to target. It returns `null` if no path is found.

#### Exceptions

- `ArgumentNullException`: Thrown if either `startNode` or `targetNode` is null.
- `Exception`: A generic exception is thrown if a loop is detected in the path backtracking process (indicated by the count variable becoming less than 0).

#### Algorithm Summary

1. **Initialization**: It starts by checking if the start or target nodes are null and throws an exception if they are. Then it initializes two lists, `toSearch` and `processed`, with `toSearch` containing only the `startNode`.

2. **Search Loop**: The method enters a loop that continues until there are no more tiles to search:
   - It picks the current tile (`current`) to process from `toSearch` based on the lowest F cost (or H cost if F costs are equal).
   - If the current tile is the target node, it constructs the path by backtracking through the `Connection` properties of the tiles.
   - For each walkable neighbor of the current tile that has not been processed, it calculates the cost to reach that neighbor from the start node (`G` cost).
   - If the neighbor is not in `toSearch` or the new `G` cost is lower than the neighbor's current `G` cost, it updates the neighbor's `G` and `Connection` properties and, if not already in `toSearch`, adds the neighbor to `toSearch`.

3. **Path Construction**: If the target node is reached, the method backtracks from the target node to the start node by following each tile's `Connection` property, constructing the path list as it goes.

4. **Return**: The method returns the constructed path list if the target node is reached; otherwise, it returns `null`.

## Notes

- The method includes commented-out `Debug.Log` statements, which could be useful for debugging the pathfinding process during development.
- The `FindPath` method uses a safeguard `count` variable to prevent infinite loops during path backtracking, which suggests the pathfinding algorithm is designed to handle potential cyclical references between tiles.