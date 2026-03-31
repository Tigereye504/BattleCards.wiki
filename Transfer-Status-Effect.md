'transfer_status'

Removes one or more status effects from an entity, applying them to another.

## Arguments
* type (string: "") - the status effect transferred. If defined, all other arguments but userToTarget are ignored.
* count (scalar: -1) - the number of status effects to remove.
* targetPositive (boolean: true) - determines if beneficial effects will be transferred.
* targetNegative (boolean: true) - determines if detrimental effects will be transferred.
* userToTarget (boolean: true) - determines if the user is forcing effects upon or stealing from the target.