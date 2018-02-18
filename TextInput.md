A TextInput is an input field for text.

***

## Constructor

```coffeescript
myTextInput = new TextInput
    #placeholder: 'Enter your name'
    #disabled: false
```
***

## Properties

### _textInput_.placeholder \<string>

The text input's placeholder text. Constructor only.

```coffeescript
myTextInput = new TextInput
    placeholder: 'Enter your name'
```

### _textInput_.disabled \<boolean>

Whether the TextInput should be disabled.

```coffeescript
myTextInput = new TextInput
    disabled: true

myTextInput.disabled = false

myTextInput.on "change:disabled", (value) ->
    print 'Is the text input disabled? ' + value
```

### _textInput_.value \<string>

The value of the TextInput.

```coffeescript
myTextInput = new TextInput
    value: 'Go team Krill!'

myTextInput.value = 'Go team Whales!'

myTextInput.on "change:value", (value) ->
    print 'The text input's value is: ' + value
```

------

## Methods

### _textInput_.forceBlur()

Force the TextInput to lose focus. On mobile, this will close the keyboard.

```coffeescript
myTextInput.forceBlur()
```