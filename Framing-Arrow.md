|ID|9|
|-|-|

### Get Command
```
/ca arrow 9
```

### Description
Hit entities will shoot out a new identical arrow in the direction of where they are looking at.

### Details
- The abilities of the arrow will be carried over, including the framing ability, meaning the ability can be recursively activated.
- If an entity was hit by this arrow and shot out a new arrow, the new arrow's shooter will be set to that entity, meaning that any other entity hit by the new arrow, may switch target to the firstly-hit entity.
- Everything of the original arrow will be copied to the new one (e.g. piercing, base damage, flame, punch, critical).
- The max recursive depth is 8.