A segment has multiple options, only one of which may be active at a time, and buttons for selecting the active option. Segments normally have more than two options: if only two options are needed, consider using a Toggle instead.

***

## Constructor

```coffeescript
mySegment = new Segment
    #options: ['Left', 'Center', 'Right']
    #icon: false
    #active: 0
```
***

## Properties

### _segment_.options \<array>

The segment's button labels, provided as an array of strings. The segment will use the strings as labels for the segment's buttons, and will create as many buttons as there are strings. Constructor only.

```coffeescript
mySegment = new Segment
    options: ['basketball', 'football', 'soccer']

mySegment = new Segment
    options: ['XS', 'S', 'M', 'L', 'XL']
```

### _segment_.icon \<boolean>

Whether to use the strings provided in options argument as icon names, rather than text labels. If set to true, the Segment will show (or attempt to show) icons using the options provided. Constructor only. 

```coffeescript
mySegment = new Segment
    options: ['basketball', 'football', 'soccer']
    icon: true
```

### _segment_.active \<number>

Which of the segment's options should be active. The left-most option will always be 0. For a Segment with three options, the right-most option would be 2.

```coffeescript
mySegment = new Segment
    options: ['basketball', 'football', 'soccer']
    active: 1

mySegment.active = 2

mySegment.on "change:active", (value, index, button) -> 
    print "Is segment segment? " + value
```

