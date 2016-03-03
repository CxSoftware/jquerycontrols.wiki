The generation support these non standard DOM elements in the HTML (XML):

## rxevent

Exposes an [Observable](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/observable.md) which you can subscribe to from external code and trigger from local code. This method is preferred over the _event_ element. When a rxevent is declared, you must include [RxJS](https://github.com/Reactive-Extensions/RxJS) as a dependency.

An rxevent can be declared using this syntax (MyRxControl.jc):

```xml
<div>
  <rxevent name="updated" />
  <button localAlias="myButton">Trigger updated event!</button>
</div>
```

Then, to subscribe to the event, just use its name from your code as an Observable (in this case, _updated_):

```javascript
var mrxc = new MyRxControl ();
mrxc.updated.subscribe (function () { console.log ('The event was triggered!'); });
```

In order to wire other event to the trigger, just use event name in your script (MyRxControl.js):

```javascript
myButton.click (function (ev) { updated.onNext (ev); });
```


## event

The event element creates an event you can subscribe to. Please note that the event element **will be deprecated** in favor of rxevent.

An event can be declared using this syntax (MyNewControl.jc):

```xml
<div>
  <event name="updated" />
  <button localAlias="myButton">Trigger updated event!</button>
</div>
```

Then, to subscribe to the event, just use its name from your code (in this case, _updated_):

```javascript
var mnc = new MyNewControl ();
mnc.updated (function () { console.log ('The event was triggered!'); });
```

In order to wire other event to the trigger, just use the _trigger_ prefix in your script (MyNewControl.js):

```javascript
myButton.click (triggerUpdated);
```

## property

A property can be defined for a control using the _property_ tag:

```xml
<div>
  <property name="count" />
</div>
```

Then, it can be access inside the control script using _control.name_. For example:

```javascript
control.count (10);
```

When a value is defined, it's saved by the function. If a value is not defined, the current value is returned:

```javascript
control.count (20);
console.log (control.count()); // Prints 20 to the console log
```

You can access the property from an external script using it's name. For example:

```javascript
var mnc = new MyNewControl ();
mnc.count (30);
console.log (mnc.count ()); // Prints 30 to the console log
```
