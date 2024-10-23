Farsighted Mobs adds additional predicates for more flexibility in rule configuration. The additional predicates are listed below.

# Entity sub-type predicates
These predicates provide additional options for the `type` field in the `type_specific` entity predicate.

- `farsightedmobs:monster`: Evaluates to true for any entity extending the Monster class. This generally includes all hostile mobs, including those added by other mods. Has no fields.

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