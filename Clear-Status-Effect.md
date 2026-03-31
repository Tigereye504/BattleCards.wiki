'clear_status'

Removes one or more status effects from the target, or user if there is no target.

This effect has two modes. If 'type' is defined, it will simply remove that status effect. Otherwise it removes a number of effects equal to count. If less than 0, remove any number of effects.

## Arguments
* type (string: "") - the status effect removed. If defined, all other arguments are ignored.
* count (scalar: -1) - the number of status effects to remove.
* targetPositive (boolean: true) - determines if beneficial effects will be removed.
* targetNegative (boolean: true) - determines if detrimental effects will be removed.