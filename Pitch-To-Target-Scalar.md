'pitch_to_target_scalar'

As a scalar: returns the pitch between an entity's facing and target's position.
As a effect: sets the context scalar to the above and calls its child effects.

## Arguments
* effects (list[effect]: []) - Effects applied to the target if used as an effect.
* userElseTrackedEntity (boolean: true) - Determines which entity the distance is measured to.
* degElseRad (boolean: true) - Determines if the pitch is measured in degrees or radians.