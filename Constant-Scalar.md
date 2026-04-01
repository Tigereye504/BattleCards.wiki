'constant_scalar'

As a scalar: returns the passed value.
As a effect: sets the context scalar to the above and calls its child effects.

There is little reason to use this function explicitly. Passing a primitive int, float, or double to a scalar argument is parsed as a constant scalar.

## Arguments
* effects (list[effect]: []) - Effects applied to the target if used as an effect.
* amount (scalar: 0) - a scalar.