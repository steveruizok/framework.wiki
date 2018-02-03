A Sortable part of a group of Sortables that may be dragged into new positions. Sortables are essentially plain transparent Layers, however other layers may be added as children to Sortables.

***

## Constructor

```coffeescript
positions = []

for i in [0...3]
    new Sortable
	positions: positions
        #padding: 16
```
***

## Properties

### _sortable_.positions \<array>

An array to hold the sortable positions. Constructor only.

```coffeescript
positions = []

for i in [0...3]
    sortable = new Sortable
	positions: positions
```

### _sortable_.padding \<number>

The distance between this sortable and the one before it.

```coffeescript
positions = []

for i in [0...3]
    sortable = new Sortable
	positions: positions
        padding: 16
```