|ID|15|
|-|-|

### Get Command
```
/ca arrow 15
```

### Description
Heals the shooter when hit entities.

### Details
- The formula for the heal amount is the following:
```
// pseudo code
if (hit 1 mob only) {
  heal_amount = 1
} else {
  heal_amount = ((hit entity count)^3)/2
}
```
- So when hit 1 mob heals 1 health, hit 2 mobs heals 4 health, hit 3 mobs heals 13.5 health, hit 4 mobs heals 32 health...