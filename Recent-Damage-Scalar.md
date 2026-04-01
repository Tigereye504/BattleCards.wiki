'recent_damage_scalar'

As a scalar: returns an entity's last damage taken, or 0 if it occurred too long ago.
As a effect: sets the context scalar to the above and calls its child effects.

## Arguments
* effects (list[effect]: []) - Effects applied to the target if used as an effect.
* maxTicks (scalar: 20) - How recently the damage must have been dealt in ticks
* userElseTarget (boolean: true) - Determines which entity's damage is considered.