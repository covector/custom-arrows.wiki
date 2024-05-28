|ID|8|
|-|-|

### Get Command
```
/ca arrow 8
```

### Description
Damage all non-player living entities within a 3.5 radius of where the arrow landed on the ground (The [pierceLevel + 1] nearest will be damaged).

### Details
- The splash damage is baseArrowDamage * 6.5 (baseArrowDamage is around 2 for a normal unenchanted bow)
- On-hit ability of other arrows (when using a bow with more than 1 slot) will be triggered for the splash-damaged mobs.
- The splash damage can be modified by other arrows (e.g. half health arrow and percentage damage arrow)
- The max splash damage target count only depends on the Piercing enchantment level. So even if:
  - Bow with piercing 2, the arrow landed on the ground after piercing 2 mobs, still [pierceLevel + 1] = 3 (Not 1) nearest mobs will receive the splash damage.