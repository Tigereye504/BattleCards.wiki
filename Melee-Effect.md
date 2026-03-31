# Melee Effect
'melee'  

Simulates a melee attack, applying effects to one or more targets in front of the user.  

## Arguments
* reach (scalar: 3.5) - The length of the attack's hitbox cone in blocks.  
* maxAngle: (scalar: 30) - The angular radius of the attack's hitbox cone in degrees.  
* isSweep (boolean: true) - if true, hits all targets in cone. If false, hits nearest target.  
* retainOnMiss (boolean: false) - If true, the card is not discarded if no targets are hit.  
* onHit: (list[effect]: []) - Effects applied to each target hit.  
* onMiss: (list[effect]: []) - Effects applied to the user if no targets are hit.  