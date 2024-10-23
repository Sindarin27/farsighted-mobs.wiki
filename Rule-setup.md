Farsighted Mobs uses a datapack-based configuration from version 3.0.0 onwards. Configuration is based on *rules*: conditions that are tested for an entity upon spawning and effects that are applied when the conditions match. This page will explain how to create such rules.

Rules are located in the `data/[id]/farsightedmobs_spawn_attributes` folder of your datapack as json objects, similar to recipes or advancements in vanilla. All rule files are structured according to the following format.

### Legend
- *: If parent field is written, this field is required.

### Format
- The root tag.
    - attributes*: A single [attribute changer](#attribute-changer) or an array of attribute changers. 
    - condition*: [Predicate](https://minecraft.wiki/w/Predicate#Other_predicates) that needs to succeed for the rule to be applied.
    - priority: Priority of the rule as integer value. Lower priority rules are applied first. If a higher priority rule changes the base value or adds a modifier with the same ID as a lower priority rule, it replaces the changes of a rule with lower priority. Defaults to 0.

The context supplied to the predicate has access to the entity being spawned. The closest player is included as the attacker (for lack of better options) and the origin is set to the entity's position. Misode's [Predicate Generator](https://misode.github.io/predicate/) is a useful tool for generating these conditions, though it does not include any of the additional predicates added by this mod.

### Attribute changer
Attribute changers define the changes a rule should make to the mob's attributes upon spawning. Each attribute changer is defined as:

- The root tag.
    - key*: The name of the [attribute](https://minecraft.wiki/w/Attribute) this modifier is to act upon.
    - base: [Base value provider](#base-value-provider) to use for the attribute if the predicate evaluates to true.
    - modifier: Modifier to add for the attribute if the predicate evaluates to true.
        - id*: The unique [resource location](https://minecraft.wiki/w/Resource_location) to identify this modifier.
        - amount*: Amount of change from the modifier.
        - operation*: Modifier operation. Can be `add_value`, `add_multiplied_base` or `add_multiplied_total` See [Attribute Modifiers](https://minecraft.wiki/w/Attribute#Modifiers) for info.

### Base value provider
Base values can be defined as a constant value or as an object.

A [Number provider](https://minecraft.wiki/w/Loot_table#Number_provider), which will set the base value.

Or:

- The root tag.
    - value*: A [Number provider](https://minecraft.wiki/w/Loot_table#Number_provider), which will set the base value if the condition matches.
    - condition: Condition for replacing the base value. Can be `always` (default), `greater_than_base` or `smaller_than_base`. If the condition is `greater_than_base`, the base value of the attribute is only replaced if `value` is bigger than the original base value. If the condition is `smaller_than_base`, the base value of the attribute is only replaced if `value` is smaller than the original base value.

# Examples
```json
{
  "condition": {
    "condition": "minecraft:entity_properties",
    "entity": "this",
    "predicate": {
      "type": "minecraft:creeper"
    }
  },
  "attributes": {
    "key": "minecraft:generic.follow_range",
    "modifier": {
      "id": "farsightedmobs:creeperbonus",
      "amount": 2,
      "operation": "add_value"
    }
  }
}
```
Increase the follow range of creepers by 2. 

```json
{
  "condition": {
    "condition": "minecraft:entity_properties",
    "entity": "this",
    "predicate": {
      "type_specific": {
        "type": "farsightedmobs:monster"
      }
    }
  },
  "attributes": {
    "key": "minecraft:generic.follow_range",
    "base": {
      "value": 24,
      "condition": "greater_than_base"
    }
  },
  "priority": -1
}
```
Set the base follow range of monsters to 24 if its original base follow range was lower. It is left unchanged for mobs that already have a higher follow range, such as zombies or mobs whose follow range got increased above 24 by a rule with a priority < -1.

```json
{
  "condition": {
    "condition": "minecraft:entity_properties",
    "entity": "attacker",
    "predicate": {
      "type_specific": {
        "type": "minecraft:player",
        "advancements": {
          "minecraft:adventure/kill_a_mob": false
        }
      }
    }
  },
  "attributes": {
    "key": "minecraft:generic.max_health",
    "base": {
      "value": {
        "min": 2,
        "max": 6
      },
      "condition": "smaller_than_base"
    }
  }
}
```
Decrease the health of entities spawned before the nearest player got the advancement "Monster Hunter" to a random value between 1 and 3 hearts. Remember that rules are evaluated *upon spawning*, so mobs that spawned before the player got the advancement will stay at 2 hearts even after the player made the advancement and only new mobs will spawn with their usual health.

```json
{
  "condition": {
    "condition": "minecraft:all_of",
    "terms": [
      {
        "condition": "minecraft:entity_properties",
        "entity": "this",
        "predicate": {
          "type": "minecraft:creeper"
        }
      },
      {
        "condition": "minecraft:weather_check",
        "raining": true
      }
    ]
  }
,
  "attributes": [{
    "key": "minecraft:generic.scale",
    "modifier": {
      "id": "farsightedmobs:well_watered_creeper",
      "amount": 0.2,
      "operation": "add_multiplied_total"
    }
  }, {
      "key": "minecraft:generic.max_health",
      "modifier": {
        "id": "farsightedmobs:well_watered_creeper",
        "amount": 0.5,
        "operation": "add_multiplied_total"
      }
    }
  ]
}
```
Make creepers spawned during rain 20% bigger and increase their health by 50%.