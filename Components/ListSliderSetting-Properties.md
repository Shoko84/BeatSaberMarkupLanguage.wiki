# Properties
- text<br>Value: `string`<br>Descrption: Text for setting label
- on-change<br>Value: `UIAction(object)`<br>Descrption: Fires event on change even if not applying value, object does not need to be generic but the object in the list must be of the type you use in your parameter
- value<br>Value: `UIValue;object`<br>Descrption: Associated variable, gets and sets value from this variable. Object does not need to be generic but the object in the list must be of the type of this UIValue.
- set-event<br>Value: `event`<br>Default: `apply`<br>Descrption: sets `value` when event is received.
- get-event<br>Value: `event`<br>Default: `cancel`<br>Descrption: receives `value` when event is received
- options<br>Value: `List<object>`<br>Descrption: list of options must be generic list of objects
- formatter<br>Value: `UIAction(object);string`<br>Descrption: If you don't want to use the ToString representation of your object you can have a formatter return how you'd like it displayed. Parameter does not need to be generic object but must be of the type of your object.
- apply-on-change<br>Value: `bool`<br>Descrption: sets `value` on every change even without receiving a set-event
