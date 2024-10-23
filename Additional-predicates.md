Farsighted Mobs adds additional predicates for more flexibility in rule configuration. The additional predicates are listed below.

# Entity sub-type predicates
These predicates provide additional options for the `type` field in the `type_specific` entity predicate.

`farsightedmobs:monster`: Evaluates to true for any entity extending the Monster class. This generally includes all hostile mobs, including those added by other mods. Has no fields.

## Example usages
```json
{
  "predicate": {
    "type_specific": {
      "type": "farsightedmobs:monster"
    }
  },
  "attribute": "minecraft:generic.follow_range",
  "base": 32
}
```
Set the base value of the `minecraft:generic.follow_range` attribute to 32 for all monsters.

# Top-level conditions
These predicates provide additional options for the `condition` field in predicates.

`difficulty`: Succeeds if the [world's difficulty](https://minecraft.wiki/w/Difficulty#World_settings) matches the value or range provided.

- value*: Value or range of values to test the difficulty against. Difficulty ranges from 0 to 3, where 0 is peaceful, 1 easy, 2 medium, and 3 hard. Format is the same as vanilla's value_check's `range` field.

`local_difficulty`: Succeeds if the [regional/local difficulty](https://minecraft.wiki/w/Difficulty#Regional_difficulty) matches the value or range provided.

- value*: Value or range of values to test the difficulty against.
    - min: The minimum value.
    - max: The maximum value.

`clamped_local_difficulty`: Succeeds if the [clamped local/regional difficulty](https://minecraft.wiki/w/Difficulty#Clamped_regional_difficulty) matches the value or range provided.

- value*: Value or range of values to test the difficulty against.
    - min: The minimum value.
    - max: The maximum value.

`moon_phase`: Succeeds if the [moon phase](https://minecraft.wiki/w/Moon#Phases) matches the value or range provided.

- value*: Value or range of values to test the moon phase against. Moon phases range from 0 to 7, where 0 is a full moon, 1 a waning gibbous, et cetera. Compatibility with mods changing the moon cycle *should* work but has not been tested explicitly. Format is the same as vanilla's value_check's `range` field.

`moon_phase`: Succeeds if the [moon brightness](https://minecraft.wiki/w/Difficulty#Moon_phase) matches the value or range provided.

- value*: Value or range of values to test the moon brightness against. Moon brightness ranges from 0 to 1. Compatibility with mods changing the moon cycle *should* work but has not been tested explicitly. 
    - min: The minimum value.
    - max: The maximum value.

## Example usages
```json
{
  "condition": {
    "condition": "farsightedmobs:difficulty",
    "value": 3
  },
  "attribute": "minecraft:generic.follow_range",
  "modifier": {
    "id": "farsightedmobs:hardbonus",
    "amount": 8,
    "operation": "add_value"
  }
}
```
Adds 8 to the follow range if the difficulty is set to hard.