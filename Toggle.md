A toggle has two states, on and off, and has two buttons for selecting the state.

***

## Constructor

```coffeescript
myToggle = new Toggle
    #options: ['Off', 'On']
    #icon: false
    #toggled: false
```
***

## Properties

### _toggle_.options \<array>

The toggle's two button labels, provided as an array of two strings. The toggle will use the strings as labels for the toggle's on and off buttons. Generally speaking, the more affirmative option should be the second string. Constructor only.

```coffeescript
myToggle = new Toggle
    options: ['Inactive', 'Active']
```

### _toggle_.icon \<boolean>

Whether to use the strings provided in options as icon names, rather than text labels. If set to true, the Toggle will show (or attempt to show) icons using the options strings provided. Constructor only. 

```coffeescript
myToggle = new Toggle
    options: ['pizza', 'apple']
    icon: true
```

### _toggle_.toggled \<bool>

Whether the toggle should be toggled or not. If true, the right-hand button will be active. If false, the left-hand button will be active.

```coffeescript
myToggle = new Toggle
    toggled: true

myToggle.toggled = false

myToggle.on "change:toggled", (value, index, button) -> 
    print "Is toggle toggled? " + value
```

