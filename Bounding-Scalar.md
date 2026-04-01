'bounding_scalar'

As a scalar: returns the passed value bounded between low and high. If low >= high, returns high.
As a effect: sets the context scalar to the above and calls its child effects.

## Arguments
* effects (list[effect]: []) - Effects applied to the target if used as an effect.
* value (scalar: x_scalar) - a scalar to be bounded. Defaults to the context scalar.
* high (scalar: Float.MAX_VALUE) - the high bound. Throws a warning if both high and low are undefined.
* low (scalar: Float.MIN_VALUE) - the low bound. Throws a warning if both high and low are undefined.