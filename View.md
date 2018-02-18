A View is a unique screen in your project. It's essentially a full screen scroll component with special hooks into the App component. 

### Lifecycle Methods

Views are Framework's secret to supporting Very Large Prototypes. The basic idea is that a View's content is only ever present while the View itself is showing. When the App loads a View, the View creates its content right then and there. When the App navigates away, the View erases its content.

To make this happen, Views have two "lifecycle" methods: `load` and `unload`. 

When the App navigates to a View, its `load` method fires. When the App shows a different View, the View runs its `unload` method. Then the View _destroys all of its child Layers_ except for `View.content` -- and all of `content`'s children, too. When the App navigates back to the View, either through a `showNext` or `showPrevious`, the View runs its `load` method again.

For this to work, the View's `load` method **must** be used to create a View's content. Any descendants that are *not* created using the View's `load` method will be erased after the View unloads (and not re-created when it loads again).


___

## Constructor

```coffeescript
myView = new View
    #title: 'Getting Started'
    #padding: {top: 16, left: 16, right: 16}
    #key: '0.0.1 My View'

myView.onLoad ->
    new Layer
        parent: @content

app.showNext(myView)
```
___

## Properties

### _view_.title \<string>

The view's title. If the App is set to change its title based on the current view, this property will be used for the app's title.

```coffeescript
myView = new View
    title: 'Home'
 
myView.title = 'Home'
```

### _view_.padding \<object>

The padding to use for new children. Layers with edges outside of the padding will be adjusted to fit into it. Changing a view's `padding` won't affect children already added to the view. To turn off padding, set a `null` value. When a View is created, its default paddings are `{top: 16, left: 16, right: 16}`.

```coffeescript
myView = new View
    padding: {top: 16, left: 16, right: 16}
    
myView.padding = {top: 16, left: 16, right: 16}
```

### _view_.key \<object>

Adds a fixed label to the View for testing and demonstration purposes. Constructor only.

```coffeescript
myView = new View
    key: "0.0.1 My View"
```


### _view_.preserveContent \<boolean>

By default, all Views destroy their content when the View unloads. This is right and natural, but it may cause problems on certain drill-down interfaces, such as when returning to the results of a search. To prevent the View from resetting when it unloads, you can enable `preserveContent`. 

```coffeescript
myView = new View
    preserveContent: true
    
myView.preserveContent = true
```


### _view_.oneoff \<boolean>

If enabled, the View will destroy itself after it unloads. 

```coffeescript
myView = new View
    oneoff: true
    
myView.oneoff = true
```

### _view_.load \<function>

When the App shows a new View, it will run the View's `load` method with three arguments: the app instance, the App's new current view (`this` view), and the app's previous View. This method should be used to create all of the View's content (Layers, etc). 

A View **must** have a `load` property - you'll get an error if you try to show a View that doesn't have one.

```coffeescript
myView = new View
    load: (app, current, previous) -> 
        print 'hello world!'

        new Layer
            parent: @

myView.load = (app, current, previous) ->
    print 'hello world!'
    new Layer
        parent: @

app.showNext(myView) # prints 'hello world!'
```

Additional event listeners may also be added to the view's `load` using standard events, shown in the __Events__ section below.

### _view_.unload \<function>

When the App navigates away from a View, it will run the View's `unload` method with three arguments: the app instance, the App's new current View, and the app's previous View (`this` view). This method will run just before the View destroys its sublayers. 

A View does not need to have an `unload` property.

```coffeescript
myView = new View
    unload: (app, current, previous) -> 
        print 'goodbye world!'

myView.load = (app, current, previous) ->
    print 'goodbye world!'

app.showNext(myView)
app.showNext(myOtherView) # prints "goodbye world!"
```

Additional event listeners may also be added to the view's `unload` using standard events, shown in the __Events__ section below.

------

## Methods

### _view_.onLoad( \<function> )

A Framerish shortcut for setting a view's `load` callback.

```coffeescript
myView.onLoad -> print 'Hello world!'
```

### _view_.onUnload( \<function> )

A Framerish shortcut for setting a view's `unload` callback.

```coffeescript
myView.onUnload -> print 'Goodbye world!'

```

------

## Events

### _view_.on "load"

Events may be added to the View using the `"load"` event. Adding listeners will not change or replace the view's `load` property.

```coffeescript
myView.on "load", -> print "view is loaded!"
```

### _view_.on "unload"

Events may be added to the View using the `"unload"` event. Adding listeners will not change or replace the view's `unload` property.

```coffeescript
myView.on "unload", -> print "view just unloaded!"
```

------

