'absorption_scalar'

As a scalar: returns a value based on the user's or target's absorption.
As a effect: sets the context scalar to the above and calls its child effects.

## Arguments
* effects (list[effect]: []) - Effects applied to the target if used as an effect.
* userElseTarget (boolean: true) - Determines which entity's absorption is returned.
* replaceElseAdd (boolean: true) - Determines if the context scalar is replaced with the entity's absorption, or added to.
* absoluteElseRatio (boolean: true) - Determines if this return the entity's raw absorption value, or ratio of absorption to max health (ex. an entity with 5 absorption and 20 max health would return 5 if this is true, 0.25 if false).