# Description
Display a vertical container
# Tag Aliases
- `vertical`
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
    <text text='Vertical layout' align='Center' font-size='8'/>
  </horizontal>
  <horizontal horizontal-fit='PreferredSize'>
    <text text='Top text'/>
  </horizontal>
  <horizontal horizontal-fit='PreferredSize'>
    <button text='Mid button'/>
  </horizontal>
  <horizontal horizontal-fit='PreferredSize'>
    <text text='Buttom text'/>
  </horizontal>
</vertical>
```

![](https://i.imgur.com/iI7NdgB.png)