# Description
Generate buttons handling [Tab] items
# Tag Aliases
- `tab-select`
- `tab-selector`
# Components
- [HorizontalOrVerticalLayoutGroup]
- [LayoutGroup]
- [RectTransform]
- [TabSelector]
# Example Usage
```xml
<bg>
    <tab-selector tab-tag='tab-test' />
    <tab tags='tab-test' tab-name='Buttons' anchor-max-y='0.75' anchor-min-x='0.2' anchor-max-x='0.8'>
      <grid cell-size-y='9' cell-size-x='28' spacing-x='4' spacing-y='4'>
        <button text='One' pref-width='28' pref-height='9'></button>
        <button text='Two' pref-width='28' pref-height='9'></button>
        <button text='Three' pref-width='28' pref-height='9'></button>
        <button text='Four' pref-width='28' pref-height='9'></button>
        <button text='Five' pref-width='28' pref-height='9'></button>
        <button text='Six' pref-width='28' pref-height='9'></button>
        <button text='Seven' pref-width='28' pref-height='9'></button>
        <button text='Eight' pref-width='28' pref-height='9'></button>
        <button text='Nine' pref-width='28' pref-height='9'></button>
        <button text='Ten' pref-width='28' pref-height='9'></button>
        <button text='Eleven' pref-width='28' pref-height='9'></button>
        <button text='Twelve' pref-width='28' pref-height='9'></button>
      </grid>
    </tab>
    <tab tags='tab-test' tab-name='Texts' anchor-max-y='0.85'>
      <vertical>
        <horizontal bg='round-rect-panel' pad='5'>
          <text text='Just a dummy text' font-size='6' align='Center'/>
        </horizontal>
        <horizontal bg='round-rect-panel' pad='5'>
          <text text='Yeet' font-size='6' align='Center'/>
        </horizontal>
      </vertical>
    </tab>
    <tab tags='tab-test' tab-name='Clickable texts' anchor-max-y='0.85' anchor-min-x='0.2' anchor-max-x='0.8'>
      <horizontal>
        <vertical bg='round-rect-panel' pad='5' pad-left='10' pad-right='10' spacing='6'>
          <clickable-text text='Click me!' font-size='5' align='Center'/>
          <clickable-text text='Click me!' font-size='5' align='Center'/>
          <clickable-text text='Click me!' font-size='5' align='Center'/>
          <clickable-text text='Click me!' font-size='5' align='Center'/>
        </vertical>
        <vertical bg='round-rect-panel' pad='5' pad-left='10' pad-right='10' spacing='6'>
          <clickable-text text='Click me!' font-size='5' align='Center'/>
          <clickable-text text='Click me!' font-size='5' align='Center'/>
          <clickable-text text='Click me!' font-size='5' align='Center'/>
        </vertical>
      </horizontal>
    </tab>
</bg>
```
This example will display three tabs respectively with buttons, texts and clickable texts.

![](https://i.imgur.com/gnJobep.png)