'multiplication_scalar'

As a scalar: returns the product of a and b.
As a effect: sets the context scalar to the above and calls its child effects.

## Arguments
* effects (list[effect]: []) - Effects applied to the target if used as an effect.
* a (scalar: 0) - a scalar to be multiplied. Throws an warning if undefined.
* b (scalar: 0) - a scalar to be multiplied. Throws an warning if undefined.