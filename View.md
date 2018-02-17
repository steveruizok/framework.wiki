A View is a unique screen in your project. It's essentially a full screen scroll component.

Views are managed by the App component and have special hooks into the App component that help manage your project's flow. For example, if your App's `chrome` is set to `ios`, the view's `title` will appear in the App's header when the App shows the view.

___

## Constructor

```coffeescript
myView = new View
    #title: 'Getting Started'
    #padding: {top: 16, left: 16, right: 16}

myView.onLoad ->
    new Layer
        parent: @content

app.showNext(myView)
```

### Lifecycle Methods

Views are Framework's secret to supporting Very Large Prototypes. The basic idea is that a View's content is only ever present while the View itself is showing. When the App loads a View, the View creates its content right then and there. When the App navigates away, the View erases its content.

To manage this, Views have several "lifecycle" methods: `load` and `unload`. 

When the App navigates to a View, its `load` method fires. When the App navigates away to show a different View, the View runs its `unload` method, then performs a little prolicide: it _immediately destroys_ all of its child Layers except for `content`, and all of `content`'s children, too. This returns the View to a blank slate. When the App navigates back to the View, either through a `showNext` or `showPrevious`, the View runs its `load` method again.

For this to work, the View's `load` method **must** be used to create a View's content. Any descendants that are *not* created using the View's `load` method will be erased after the View unloads (and not re-created when it loads again).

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

### _view_.onLoad(callback \<function> )

A Framerish shortcut for setting a view's `load` callback.

```coffeescript
myView.onLoad -> print 'Hello world!'
```

### _view_.onUnload(callback \<function> )

A Framerish shortcut for setting a view's `unload` callback.

```coffeescript
myView.onUnload -> print 'Goodbye world!'

```

------

## Events

### _view_.on "load"

Events may be added to the view using the `"load"` event. Adding listeners will not change or replace the view's `load` property.

```coffeescript
myView.on "load", -> print "view is loaded!"
```

### _view_.on "unload"

Events may be added to the view using the `"unload"` event. Adding listeners will not change or replace the view's `unload` property.

```coffeescript
myView.on "unload", -> print "view just unloaded!"
```

------

