# Description
A modal that can be opened up with UI events
# Tag Aliases
- `modal`
# Components
- [Backgroundable]
- [ModalView]
- [RectTransform]
# Example Usage
```xml
<bg>
  <vertical child-control-height='false'>
    <horizontal bg='panel-top' pad-left='15' pad-right='15' horizontal-fit='PreferredSize'>
      <text text='Modal' align='Center' font-size='8'/>
    </horizontal>
    <horizontal horizontal-fit='PreferredSize'>
      <button text='Click me!' click-event='show-new' />
    </horizontal>
    <modal show-event='show-new' hide-event='close-modal' size-delta-x='100' size-delta-y='50' click-off-closes='true'>
      <vertical child-control-height='false'>
        <horizontal bg='panel-top' pad-left='10' pad-right='10' horizontal-fit='PreferredSize'>
          <text text='yeet saber' align='Center' font-size='8'></text>
        </horizontal>
        <horizontal bg='round-rect-panel' pad='5'>
          <text text="Isn't that AWESOME ?!" align="Center" font-size="5"></text>
        </horizontal>
        <horizontal>
          <button text='Close' click-event='close-modal' />
        </horizontal>
      </vertical>
    </modal>
  </vertical>
</bg>
```
This example shows how you can interact with a modal with some buttons.

![](https://i.imgur.com/YreCANE.png)