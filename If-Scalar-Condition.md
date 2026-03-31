'if_scalar'

applies effects to the target if the context scalar is in the specified range

## Arguments
* effects (list[effect]: []) - Effects applied to the target if condition is met
* falseEffects (list[effect]: []) - Effects applied to the target if condition is not met
* amount (scalar: 0) - the value the context scalar is compared to
* greaterElseLesser (boolean: true) - determines if the context scalar must be greater or lesser than amount.
* acceptEqual (boolean: false) - determines if the condition is met when the context scalar = amount.