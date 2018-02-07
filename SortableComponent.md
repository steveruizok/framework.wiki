A SortableComponent will allow its children to be dragged between positions. 

When child layers are added to a SortableComponent, each layer's location is saved to a list of possible positions. As a child layer is dragged, its sibling layers will make room for the dragging layer at its nearest position. 

If a child layer has a second layer set as its `handle` property, the child layer will only respond to drag events if they occur over this layer.

Layers will animate according to their own `animationOptions` property or, if not set, the SortableComponent's `animationOptions` property.

***

## Constructor

```coffeescript
mySortable = new SortableComponent
    #closeGaps: true
    #defaultState: 
    #   scale: 1
    #   shadowY: 0
    #   shadowBlur: 0
    #draggingState: 
    #   scale: 1.07
    #   shadowY: 2
    #   shadowBlur: 16

for i in [0...3]
    new Layer
        parent: mySortable
        y: 64 * i
        height: 40
        width: 200
```
***

## Properties

### _sortable_.closeGaps \<boolean>

Whether the sortable should close up any gaps when child layers are removed or destroyed.

```coffeescript
positions = []

```coffeescript
mySortable = new SortableComponent
    closeGaps: true

layers = _.map [0...3], (i) ->
    new Layer
        parent: mySortable
        y: 64 * i
        height: 40
        width: 200

layers[2].destroy()
```

### _sortable_.padding \<number>

The distance between this sortable and the one before it. Constructor only.

```

### _sortable_.defaultState \<object>

The default state for all child layers. This is the visual state that layers should return to after being dragged.

```coffeescript
mySortable = new SortableComponent
    defaultState: 
        scale: 1
        opacity: 1

for i in [0...3]
    new Layer
        parent: mySortable
        y: 64 * i
        height: 40
        width: 200
```

### _sortable_.draggingState \<object>

The dragging state for all child layers. This is the visual state that layers should show while being dragged.

```coffeescript
mySortable = new SortableComponent
    defaultState: 
        scale: 1
        opacity: 1
    draggingState: 
        scale: 1.5
        opacity: .5

for i in [0...3]
    new Layer
        parent: mySortable
        y: 64 * i
        height: 40
        width: 200
```

## Handle

By default, dragging anywhere on a SortableComponent's child layers will cause that layer to begin dragging between positions. To limit this area to a specific "handle" for dragging, give the child layer its own child layer under the `layer.handle` property.

```coffeescript
mySortable = new SortableComponent

for i in [0...3]
    layer = new Layer
        name: 'Child layer'
        parent: mySortable
        y: 64 * i
        height: 40
        width: 200

    layer.handle = new Layer
        name: 'Handle'
        parent: layer
        x: Align.right()
        width: 44
        height: layer.height
```








