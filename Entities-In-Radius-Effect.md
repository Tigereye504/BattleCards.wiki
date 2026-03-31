'entities_in_radius'  

Applies effects to all entities in range.

## Arguments
* effects: (list[effect]: []) - Effects applied to targets in range.
* singularEffects: (list[effect]: []) - Effects applied once no matter how many entities are in range. By default, targets the nearest entity 
* radius (scalar: 1) - The radius in which entities are hit.  
* targetUser (boolean: false) - if false, the user is excluded from this effect. 
* sphereElseCylinder (boolean: false) - Determines if Y axis is considered when measuring distance to entities. 