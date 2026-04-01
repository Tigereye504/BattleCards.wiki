'random_scalar'

As a scalar: returns a random value between min and max.
As a effect: sets the context scalar to the above and calls its child effects.

## Arguments
* effects (list[effect]: []) - Effects applied to the target if used as an effect.
* minimum (scalar: 0) - The low bound of the random.
* maximum (scalar: 1) - The high bound of the random.