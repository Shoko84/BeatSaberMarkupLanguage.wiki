# Description
A horizontal container
# Tag Aliases
- `horizontal`
# Components
- [Backgroundable](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/Backgroundable-Properties)
- [ContentSizeFitter](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/ContentSizeFitter-Properties)
- [HorizontalOrVerticalLayoutGroup](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/HorizontalOrVerticalLayoutGroup-Properties)
- [LayoutElement](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/LayoutElement-Properties)
- [LayoutGroup](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/LayoutGroup-Properties)
- [RectTransform](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/RectTransform-Properties)
# Example Usage
```xml
<vertical child-control-height='false'>
  <horizontal bg='panel-top' pad-left='15' pad-right='15' horizontal-fit='PreferredSize'>
    <text text='Horizontal layout' align='Center' font-size='8'/>
  </horizontal>
  <horizontal horizontal-fit='PreferredSize' spacing='10'>
    <text text='Left text' align='Center' />
    <button text='Mid button'/>
    <text text='Right text' align='Center'/>
  </horizontal>
  <horizontal horizontal-fit='PreferredSize' spacing='10'>
    <text text='Bottom left-mid text' align='Center' />
    <text text='Bottom right-mid text' align='Center'/>
  </horizontal>
</vertical>
```
This example will display some components contained inside a horizontal container

![](https://i.imgur.com/bJYA8ke.png)