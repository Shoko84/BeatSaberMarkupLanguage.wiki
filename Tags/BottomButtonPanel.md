# Description
A button container that will appear at the bottom of the panel.

It only supports [Button](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/Button) components and will apply the same style as bottom buttons on the main menu.
# Tag Aliases
- `bottom-button-panel`
# Components
- [HorizontalOrVerticalLayoutGroup](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/HorizontalOrVerticalLayoutGroup-Properties)
- [LayoutGroup](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/LayoutGroup-Properties)
- [RectTransform](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/RectTransform-Properties)
# Example Usage
```xml
<bg>
  <vertical child-control-height='false'>
    <horizontal bg='panel-top' pad-left='15' pad-right='15' horizontal-fit='PreferredSize'>
      <text text='Bottom button panel' align='Center' font-size='8'/>
    </horizontal>
    <horizontal bg='round-rect-panel' pad-top='8' pad-bottom='8' pad-left='20' pad-right='20' horizontal-fit='PreferredSize' ignore-layout='true'>
      <text font-size='6' text='Are you a winner?!' />
    </horizontal>
  </vertical>
  <bottom-button-panel>
    <button text='Loser..'/>
    <button text='Winner!'/>
    <button text='Number one!'/>
    <button text='Champ!'/>
  </bottom-button-panel>
</bg>
```
This example will display how to use the BottomButtonPanel.