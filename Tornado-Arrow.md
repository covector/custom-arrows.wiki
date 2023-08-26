|ID|Variants|
|-|-|
|1|Small|
|2|Big|

### Get Command
#### Small Variant
```
/ca arrow 1
```
#### Big Variant
```
/ca arrow 2
```

### Description
Creates a circular aura at the hit ground position. Entities will be pulled towards its center when within the aura radius.

The small variant has a stronger pull strength, but a smaller aura radius. Conversely, the big variant has a weaker pull strength, but a larger radius.

### Details
- Players will be pulled too
- The aura is a sphere
- The small variant has radius 1, pull velocity of 2, duration of the aura is 8 seconds
- The big variant has radius 3, pull velocity of 0.25, duration of 6 seconds
- The exact definition of pull velocity:
```
// pseudo code
// run this every 2 ticks
pull_vector = pull_velocity * unit_vector_towards_center
set y component of pull_vector to entity's original velocity
set entity's velocity to pull_vector
```