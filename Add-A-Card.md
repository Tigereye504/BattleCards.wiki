Cards are defined by json files in <datapack_root>/data/<namespace>/battlecard/<name_of_card>.json, one resourcepack json, and one or more textures.

## Arguments

* replace - defaults to 'true'. If true, overwrites any existing card of matching id when read. If false, only reads the 'id' and 'variants' field, adding any new variants to the existing card's list.
* id - Required. The id of the card. This should be unique to avoid conflict with other datapacks, and ideally uses the same namespace and name as the json file itself.
* variants - Empty by default. A list of ids for visual variants of the card. These will rarely spawn in place of the base variant, allowing for 'holographic', 'full-art', or other special version of cards to exist.
* quickKeywords - Empty by default, but should be populated. Keywords associated with this card's quick effects. These are used by status effects and sleeves to know what cards to apply effects to. Current keywords are:
> * Mana Generator - Indicates the card can generate mana. Most quick effects should have this keyword.
> * Attack - Indicates the card can directly damage other entities.
> * Melee - Indicates the card can perform melee swings.
> * Projectile - Indicates the card can throw projectiles.
> * Status - Indicates the card applies status effects.
> * Healing - Indicates the card can heal entities.
> * World Editing - Indicates the card can alter the terrain.
* quickEffects - Required. A list of card effects performed when this card's quick action is used. The various card effects are listed on the main page of this wiki.
* cost - The amount of mana needed to perform this card's charged action.
* chargeKeywords - Empty by default, but should be populated. Keywords associated with this card's charge effects. These are used by status effects and sleeves to know what cards to apply effects to. See above.
* chargeEffects - Required. A list of card effects performed when this card's charge action is used. The various card effects are listed on the main page of this wiki.
* scrapValue - 1 Cardfetti by default. If placed in a crafting menu, this is what the card can be reduced to. Useful for refunding expensive crafting components or, conversely, preventing cheaply made cards from being a source of Cardfetti.

## Example

`Battlecards - Infernal Incursion/data/battlecards-nether/battlecard/spray_fire.json`
```
{
  "id": "battlecards-nether:blaze_ghast_pack/spray_fire",
  "quickKeywords": ["Attack","Projectile","Status","Mana Generator"],
  "quickComment": "4 budget (3 + 1 miss chance), 1 damage + 1 status + 2 mana",
  "quickEffects": [
    {
      "effect": "throw_card",
      "speed": 2,
      "gravity": 0.01,
      "divergence": 15,
      "onHit": [
        {
          "effect": "damage",
          "amount": 4,
          "damageType": "minecraft:on_fire",
          "afterDamage": [
            {
              "effect": "if_scalar",
              "effects": [
                {
                  "effect": "gain_mana",
                  "amount": 2
                }
              ]
            }
          ]
        },
        {
          "effect": "apply_status",
          "type": "battlecards:on_fire",
          "duration": 30
        }
      ]
    }
  ],
  "cost": 2,
  "chargeKeywords": ["Attack","Status","Projectile"],
  "chargeComment": "3 base + 2 mana = 5 budget, 3 damage + (2/2) status + 1 AoE",
  "chargeComment2": "Due to divergence, only 1 hit is expected. So damage doesn't need scaled down for multi-hitting.",
  "chargeComment3": "Fire is a common damage type. Its AP, but also frequently shut down by fire immunity.",
  "chargeEffects": [
    {
      "effect": "throw_card",
      "speed": 1.5,
      "divergence": 10,
      "count": 3,
      "countDelay": 5,
      "gravity": 0.01,
      "onHit": [
        {
          "effect": "damage",
          "amount": 7,
          "damageType": "minecraft:on_fire"
        },
        {
          "effect": "apply_status",
          "type": "battlecards:on_fire",
          "duration": 100
        }
      ]
    }
  ]
}
```
