'status_effect_magnitude_scalar'

As a scalar: returns the magnitude of a status effect on an entity
As a effect: sets the context scalar to the above and calls its child effects.

## Arguments
* effects (list[effect]: []) - Effects applied to the target if used as an effect.
* type (string: "") - The status effect measured. Throws an error if the status effect cannot be found.
* userElseTarget (boolean: true) - Determines which entity's status effect is measured.
* replaceElseAdd (boolean: true) - Determines if the context scalar is replaced with the entity's health, or added to.