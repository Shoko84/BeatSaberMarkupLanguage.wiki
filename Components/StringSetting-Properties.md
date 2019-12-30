# Properties
- text<br>Value: `string`<br>Descrption: Text for setting label
- on-change<br>Value: `UIAction(string)`<br>Descrption: Fires event on change even if not applying value
- value<br>Value: `UIValue;string`<br>Descrption: Associated variable, gets and sets value from this variable.
- initial-value<br>Value: `string`<br>Descrption: If you don't need an associated variable you can use this to set the inital value.
- set-event<br>Value: `event`<br>Default: `apply`<br>Descrption: sets `value` when event is received.
- get-event<br>Value: `event`<br>Default: `cancel`<br>Descrption: receives `value` when event is received
- apply-on-change<br>Value: `bool`<br>Descrption: sets `value` on every change even without receiving a set-event
