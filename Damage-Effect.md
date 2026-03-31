'damage'

Cause damage to the target entity, or to the user if there is no target.

## Arguments
* damage (scalar: 0) - The damage dealt by this effect.
* scalingDamage (scalar: 0) - additional damage dealt, multiplied by the context scalar.
* damageType (string: "minecraft:generic") - the type of damage dealt by this effect.
* afterDamage: (list[effect]: []) - Effects called after damage is resolved. Passes the target's final damage taken as the context scalar.