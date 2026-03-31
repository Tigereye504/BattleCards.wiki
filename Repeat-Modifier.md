'repeat'

Waits some number of ticks before applying effects. Note that the scalar are all resolved at the start of the repeat effect; for example, if incrementScalar is a Health Scalar it will not change if you lose health after the first repetition begins.

## Arguments
* effects (list[effect]: []) - Effects applied.
* count (scalar: 1) - Number of repetitions.
* delay (scalar: 0) - Ticks delayed between repetitions.
* startingScalar (scalar: x_scalar) - The context scalar passed to effects.
* incrementScalar (scalar: 0) - How much the context scalar increments each repetition.
