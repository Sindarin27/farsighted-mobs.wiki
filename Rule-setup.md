Farsighted Mobs uses a datapack-based configuration from version 3.0.0 onwards. Configuration is based on *rules*: conditions that are tested for an entity upon spawning and effects that are applied when the conditions match. This page will explain how to create such rules.

Rules are located in the `data/[id]/farsightedmobs_spawn_attributes` folder of your datapack as json objects, similar to recipes or advancements in vanilla. All rule files are structured according to the following format.

### Legend
- *: If parent field is written, this field is required.

### Format
- The root tag.
    - attribute*: The name of the [attribute](https://minecraft.wiki/w/Attribute) this modifier is to act upon.
    - base: [Base value provider](#base-value-provider) to use for the attribute if the predicate evaluates to true.
    - modifier: Modifier to add for the attribute if the predicate evaluates to true.
        - id*: The unique [resource location](https://minecraft.wiki/w/Resource_location) to identify this modifier.
        - amount*: Amount of change from the modifier.
        - operation*: Modifier operation. Can be `add_value`, `add_multiplied_base` or `add_multiplied_total` See [Attribute Modifiers](https://minecraft.wiki/w/Attribute#Modifiers) for info.
    - predicate*: Predicate applied to entity, uses same structure as advancements.
    - priority: Priority of the rule as integer value. Lower priority rules are applied first. If a higher priority rule changes the base value or adds a modifier with the same ID as a lower priority rule, it replaces the changes of a rule with lower priority. Defaults to 0.

At least one of the fields `base` and `modifier` is required. If neither of these fields is written, the rule will fail to parse. 

### Base value provider
Base values can be defined as a constant value or as an object.

Using a constant number (double) will always set the base value of the attribute to the provided value.

Or:

- The root tag.
    - value*: The constant number (double) to set the base value of the attribute to.
    - condition: Condition for replacing the base value. Can be `always`, `greater_than_base` or `smaller_than_base`. If the condition is `greater_than_base`, the base value of the attribute is only replaced if `value` is bigger than the original base value. If the condition is `smaller_than_base`, the base value of the attribute is only replaced if `value` is smaller than the original base value.

# Examples
```json
{
  "predicate": {
    "type": ["minecraft:creeper"]
  },
  "attribute": "minecraft:generic.follow_range",
  "modifier": {
    "id": "farsightedmobs:creeperbonus",
    "amount": 2,
    "operation": "add_value"
  }
}
```
Increase the follow range of creepers by 2. 

```json
{
  "predicate": {
    "type_specific": {
      "type": "farsightedmobs:monster"
    }
  },
  "attribute": "minecraft:generic.follow_range",
  "base": {
    "value": 24,
    "condition": "greater_than_base"
  },
  "priority": -1
}
```
Set the base follow range of monsters to 24 if its original base follow range was lower. This value can be overridden by rules with priority > -1, which will take the base value of this rule as the original value when evaluating their base value providers.