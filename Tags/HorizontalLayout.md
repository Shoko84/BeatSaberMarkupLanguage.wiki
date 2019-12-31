# Description
An horizontal container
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
`example.bsml`
```xml
<vertical child-control-height='false'>
  <horizontal bg='panel-top' pad-left='15' pad-right='15' horizontal-fit='PreferredSize'>
    <text text='Horizontal layout' align='Center' font-size='8'/>
  </horizontal>
  <horizontal horizontal-fit='PreferredSize' spacing='7'>
    <text text='You can have'/>
    <button text='a button'/>
    <text text='or a list'/>
    <list list-direction='Vertical' list-width='15' expand-cell='true'/>
  </horizontal>
</vertical>
```
```csharp

```
This example will display some components contained inside a horizontal container