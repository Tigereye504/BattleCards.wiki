'push'

Applies velocity to the target, or the user if there is no target.

## Arguments

* pitch (scalar: 0) - the vertical angle of motion
* yaw (scalar: 0) - the horizontal angle of motion
* magnitude (scalar: 0.3) - the force of movement. For reference, 0.3 is equal to one rank of Knockback or Punch.
* angleRelativeToUser (boolean: true) - If true, the vector is relative to the user's facing. Otherwise, it's relative to the target's facing.
* applyKnockbackRes (boolean: true) - If true magnitude is multiplied by 1-(Target's KBRes), minimum 0.
* overrideVelocity (boolean: false) - If true, the target's old velocity is overwritten.
* absolutePitch (boolean: false) - If true, the relative entity's vertical facing is disregarded.