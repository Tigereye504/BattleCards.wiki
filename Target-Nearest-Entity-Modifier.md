'target_nearest_entity'

Targets the nearest entity to the current target with effects.

## Arguments
* effects (list[effect]: []) - Effects applied to the target.
* ignoreUser (boolean: true) - If true, will not target the user.
* ignorePierced (boolean: true) - If true, will not target entities pierced by the current target.
* ignoreProjectile (boolean: true) - If true, will ignore projectile entities.
* ignoreCurrentTarget (boolean: true) - If true, will ignore the current target.
* mustBeLiving (boolean: true) - If true, will ignore non-living entities.
* targetElseTrack (boolean: true) - If false, effects target the current target. The found entity becomes the tracked entity instead.
* range (scalar: 16) - How far in blocks this effect looks for entities.