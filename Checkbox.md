A checkbox may either be checked or not.

***

## Constructor

```coffeescript
myCheckbox = new Checkbox
    #checked: false
```
***

## Properties

### _checkbox_.checked \<boolean>

Whether the Checkbox is checked.

```coffeescript
myCheckbox = new Checkbox
    checked: true

myCheckbox.checked = false

myCheckbox.on "change:checked", (checked) ->
    print 'Is checkbox checked? ' + checked
```
