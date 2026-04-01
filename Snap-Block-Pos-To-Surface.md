'snap_block_pos_to_surface'

Translates the block position in the specified direction until a non-air block is found, then applies effects.

## Arguments
* effects (list[effect]: []) - Effects applied to the new block position.
* maxDistance (scalar: 3) - Distance the block position can move to find a surface.
* maxBackwardDistance (scalar: 0) - Distance the block position can move backwards if already in a surface.
* distanceFromSurface (scalar: 0) - Distance of the final block position from a found surface.
* direction (string: "down" (or "forward" if relative)) - The direction the block position moves in. The direction is translated as follows:
> * case "" -> defaultDirection;
> * case "up","above","y" -> Direction.UP;
> * case "down","below" -> Direction.DOWN;
> * case "north","front","forward" -> Direction.NORTH;
> * case "south","back","backward","z" -> Direction.SOUTH;
> * case "east","right","x" -> Direction.EAST;
> * case "west","left" -> Direction.WEST;
* directionRelativeToEntity (boolean: false) - If true, direction is modified based on the target entity's facing.
* liquidsAreAir (boolean: false) - if true, liquids are passed through as though they were air.
* abortWithoutSurface (boolean: false) - if true, does not call effects unless a surface is found.