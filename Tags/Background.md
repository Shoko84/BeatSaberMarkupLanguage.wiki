# Description
A generic container.
# Tag Aliases
- `bg`
- `background`
- `div`
# Components
- [Backgroundable](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/Backgroundable-Properties)
- [ContentSizeFitter](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/ContentSizeFitter-Properties)
- [RectTransform](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/RectTransform-Properties)
# Example Usage
```xml
<horizontal pad='45'>
  <background bg='round-rect-panel'>
    <text align='Center' text='Inside!'></text>
  </background>
  <text align='Center' text='Outside..'></text>
  <background bg='round-rect-panel'>
    <text align='Center' text='Inside!'></text>
  </background>
  <text align='Center' text='Outside..'></text>
</horizontal>
```
This example will display some texts inside or outside background components.