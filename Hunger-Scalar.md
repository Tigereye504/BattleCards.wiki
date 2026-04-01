'hunger_scalar'

As a scalar: returns a value based on the user's or target's hunger.
As a effect: sets the context scalar to the above and calls its child effects.

## Arguments
* effects (list[effect]: []) - Effects applied to the target if used as an effect.
* userElseTarget (boolean: true) - Determines which entity's hunger is returned.
* replaceElseAdd (boolean: true) - Determines if the context scalar is replaced with the entity's hunger, or added to.
* missingElseCurrent (boolean: false) - Determines if this returns the entity's missing hunger or current hunger.
* nonPlayerHungerPerEffectLevel (scalar: 3) - For non-players, which don't have a hunger bar, determines how much hunger they are 'missing' per stack of the hunger status effect.