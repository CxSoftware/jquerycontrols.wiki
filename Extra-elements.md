The generation support these non standard DOM elements in the HTML (XML):

## event

An event can be declared using this syntax (MyNewControl.jc):

```
<div>
  <event name="updated" />
  <button localAlias="myButton">Trigger updated event!</button>
</div>
```

Then, to subscribe to the event, just use its name from your code (in this case, _updated_):

```
var mnc = new MyNewControl ();
mnc.updated (function () { console.log ('The event was triggered!'); });
```

In order to wire other event to the trigger, just use the _trigger_ prefix in your script (MyNewControl.js):

`myButton.click (triggerUpdated);`

## property

A property can be defined for a control using the _property_ tag:

```
<div>
  <property name="count" />
</div>
```

Then, it can be access inside the control script using _control.name_. For example:

`control.count (10);`

When a value is defined, it's saved by the function. If a value is not defined, the current value is returned:

```
control.count (20);
console.log (control.count()); // Prints 20 to the console log
```

You can access the property from an external script using it's name. For example:

```
var mnc = new MyNewControl ();
mnc.count (30);
console.log (mnc.count ()); // Prints 30 to the console log
```
