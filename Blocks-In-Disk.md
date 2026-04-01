'blocks_in_disk'

As a scalar: returns the magnitude of a status effect on an entity
As a effect: sets the context scalar to the above and calls its child effects.

Currently, a target number of blocks is passed to determine the size of the disk. This is admittedly a bit clunky.

## Arguments
* effects (list[effect]: []) - Effects applied to each block position.
* blocks (scalar: 5) - Number of block positions to be selected.
* direction (string: "down") - A direction perpendicular to the disk. The direction is translated as follows:
            case "" -> defaultDirection;
            case "up","above","y" -> Direction.UP;
            case "down","below" -> Direction.DOWN;
            case "north","front","forward" -> Direction.NORTH;
            case "south","back","backward","z" -> Direction.SOUTH;
            case "east","right","x" -> Direction.EAST;
            case "west","left" -> Direction.WEST;
* directionRelativeToEntity (boolean: false) - If true, direction is modified based on the target entity's facing.