|ID|Variants|
|-|-|
|10|Strong|
|11|Quick|

### Get Command
#### Strong Variant
```
/ca arrow 10
```
#### Quick Variant
```
/ca arrow 11
```
### Description
Set up a mine where the arrow landed on the ground.
The mine has 3 phases:
- Set Up Phase: The mine will be disabled if any living entity (except for the shooter) goes into the radius of the mine.
- Active Phase: The mine will enter ticking phase if any living entity (except for the shooter) goes into the radius of the mine.
- Ticking Phase: The mine will explode after a fixed amount of time.

### Details
- The strong variant has trigger radius 1, blast radius 1, damage 190, set up duration 3s, active duration 1s, ticking time 1s
- The quick variant has trigger radius 1, blast radius 2, damage 38, set up duration 1s, active duration 2s, ticking time 0.75s
- The explosion only damages non-player mobs, these mobs will be knocked upward too.