# Description
Displays a list
# Tag Aliases
- `list`
# Components
- [CustomListTableData](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/CustomListTableData-Properties)
- [LayoutElement](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/LayoutElement-Properties)
- [RectTransform](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/RectTransform-Properties)
# Example Usage
`example.bsml`
```xml
<vertical child-control-height='false'>
  <horizontal bg='panel-top' pad-left='15' pad-right='15' horizontal-fit='PreferredSize'>
    <text text='List' align='Center' font-size='8'/>
  </horizontal>
  <horizontal horizontal-fit='PreferredSize'>
    <text text='Choose one of the following:'/>
    <list list-direction='Vertical' list-width='15' expand-cell='true'/>
  </horizontal>
</vertical>
```
```csharp

```
This example will display a label followed by a simple list