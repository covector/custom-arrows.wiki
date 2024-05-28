|ID|14|
|-|-|

### Get Command
```
/ca arrow 14
```

### Description
Shoot a laser beam from the wall face hit by the arrow. The laser beam can damage non-player mobs hit by it.

### Details
- The laser beam damage is baseArrowDamage * 30 (baseArrowDamage is around 2 for a normal unenchanted bow)
- On-hit ability of other arrows (when using a bow with more than 1 slot) will be triggered for the mobs hit by the laser.
- One laser beam can hit up to 5 mobs
- If the laser beam hits another wall (within 50 blocks) before hitting 5 mobs, On-hit-ground ability of the arrow will be triggered on that newly hit blockface (including this wall laser ability, so the laser beam can rebounce recursively if each laser beam never hits up to 5 mobs).
- The max recursion depth for the rebounce is 3 