# Throw Card Effect
'throw_card'  

Create a projectile that applies card effects.  

## Arguments
* onSpawn (list[effect]: []) - Effects applied on the projectile's first tick with the projectile as the target.  
* onTick (list[effect]: []) - **DANGER!** Effects applied every tick with the projectile as the target. If abused, can have performance costs.  
* onHit (list[effect]: []) - Effects applied on hit, with the struck entity as the target.  
* onCollision (list[effect]: []) - Effect applied on collision, with the collision position as the blockPos.  

* pitch (scalar: 0) - vertical angle of throw.  
* yaw (scalar: 0) - horizontal angle of throw.  
* speed  (scalar: 1.5) - speed of throw.  
* copies (scalar: 1) - number of cards thrown. Inflexible, recommend wrapping in a Repeat Effect instead.  
* copyDelay (scalar: 1) - Effect unimplemented.  
* gravity (scalar: 0.05) - downward vector applied every tick, 0.05 is standard Minecraft gravity.  
* piercing (scalar: 0) - number of times projectile will pierce entities.  
* divergence (scalar: 0) - randomization of pitch and yaw.  
* maxCollisionCount (scalar: 1) - number of times the projectile can trigger onCollision effects.  
* originOffsetX (float: 0) - offsets spawn position of projectile to left/right of origin.  
* originOffsetY (float: 0) - offsets spawn position of projectile to above/below origin.  
* originOffsetZ (float: 0) - offsets spawn position of projectile to ahead/behind origin.  


* doCollisionEffectOnEntity (boolean: true) - if false, 'onCollision' effects only occur on block collision.  
* originRelativeToUser (boolean: true) - if false, the card instead  
* pitchRelativeToOrigin (boolean: true) - if true, the projectile inherits the pitch and yaw of its origin.  
* velocityRelativeToOrigin (boolean: true) - if true, the projectile inherits the velocity of its origin.  
* trackProjectile (boolean: true) - if true, projectile is set as child effect's tracked entity.  