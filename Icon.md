Icons show SVG icons from the [Material Design Icons](https://materialdesignicons.com/) collection.

***

## Constructor

```coffeescript
myIcon = new Icon
    icon: 'star'
```
***

## Properties

### _icon_.icon \<string>

The name of the Icon's icon. Search [Material Design Icons](https://materialdesignicons.com/) to find the one you want: unless it is very new there, it will be valid in Framework.

```coffeescript
myIcon = new Icon
    icon: 'settings'

myIcon.icon = 'settings'
```

### _icon_.color \<string>

The icon's color. 

```coffeescript
myIcon = new Icon
    icon: 'settings'
    color: '#FF0'
```

------

## Methods

### _icon_.addIcon(name \<string>, svgPathData \<string>)

Add a new SVG icon to the collection and change to that icon. There are probably easier ways to do custom icons in Framer, but if you do choose to go down this route, know that Icon's viewBox is `0 0 512 512`.

```coffeescript
myIcon.addIcon('left-triangle', "M 0,0 L 512,512 0,512 0,0")
```