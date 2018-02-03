The App component is a Flow Component with extra properties and methods for simulating a native chrome and for managing Views. It only works with Views. 

An App should be the first instance in your project, as it will bring all other Framework components into play.

***

## Constructor

```coffeescript
app = new App
    #chrome: 'ios'
    #title: 'www.framework.com'
```
***

## Properties

### _app_.chrome \<string>

Which device chrome the app should display. At the moment it has three options: `'ios'`, `'safai'` and `null`. Constructor only.

```coffeescript
myApp = new App
    chrome: 'safari'
```

### _app_.title \<string>

The app's title. If the app's chrome is set to `'safari'`, this title will be used for the Header's url.

```coffeescript
myApp = new App
    chrome: 'safari'
    title: 'www.framework.com'
```

### _app_.views \<array>

An array containing each of the Views that have so far been created.

```coffeescript
myApp = new App

myView = new View

print myApp.views # » [<View myView id:464 (0, 0) 375x667>]

```