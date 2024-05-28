# Commands

## Listing Custom Arrow IDs
```
ca list
```

## Getting Custom Arrows
```
ca arrow [ID]
```
For example, for getting marking arrow (id is 5), you can use:
```
ca arrow 5
```

## Getting Custom Bow
```
ca bow [slots]
```
You can specify how many custom arrows the bow can use at the same time, by setting the slots. If you want the bow to be able to use 2 custom arrows together:
```
ca bow 2
```

## Making Existing Bow Compatible with Custom Arrows
Holding the existing bow in your main hand, using:
```
ca bind [slots]
```