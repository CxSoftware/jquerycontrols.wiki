Regular html elements attributes are generated as the corresponding function calls by the generator. For example, if the control includes `<div id="myDiv">hello</div>`, the generator calls `attr('id', 'myDiv')` for the corresponding element. When the `class` attribute is defined, the generator calls `addClass`.

These non standard attributes can be used as well:

## alias

The alias attribute adds a property to the control object as an alias to the element. For example:

```xml
<div>
  <span alias="mySpan" />
</div>
```

Adds a property called _mySpan_ to the control object. It can be used from the control script:

```javascript
control.mySpan.css ('background', 'red');
```

It can be used from outside as well:

```javascript
var mnc = new MyNewControl ();
mnc.mySpan.css ('background', 'red');
```

## localAlias

localAlias is similar to alias, but it creates a variable that can be used only from the control script and not from outside.

A localAlias can be declared using the localAlias attribute:

```xml
<div>
  <span localAlias="mySpan" />
</div>
```

It can be used from the control script:

```javascript
mySpan.css ('background', 'red');
```

## visible

When the visible attribute has a false value, the element is hidden using jQuery's `hide()` method.

In order to hide an element, just use the visible attribute and set it to false:

```xml
<div>
  <span localAlias="myVisible" visible="true">This span is visible and this is the default!</span>
  <span localAlias="myHiddenSpan" visible="false">This span is hidden</span>
</div>
```

If you have a reference to the element, for example using a regular or a local alias, the element can be visible again calling the `show()` method:

```javascript
myHiddenSpan.show();
```


