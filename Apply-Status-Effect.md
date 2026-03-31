* Apply Status Effect
'apply_status'

Apply a status effect to the target entity, or to the user if there is no target.

** Arguments
* duration (scalar: 0) - The duration of the status effect.
* magnitude (scalar: 0) - The magnitude of the status effect. Keep in mind that magnitude is one lower in code than displayed in game.
* type (string: "") - the type of status effect applied. Will always throw an error if omitted.
