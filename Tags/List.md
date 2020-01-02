# Description
Displays a list container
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
  <horizontal bg='round-rect-panel' vertical-fit='PreferredSize' pad='5'>
    <list id='list' list-style='Simple' clickable-cells='true' list-width='30' visible-cells='3' cell-size='10'>
      <horizontal vertical-fit='Unconstrained'>
        <vertical>
          <text align='Center' text='A text' ></text>
          <clickable-text align='Center' text='A clickable text' on-click='click-action' />
          <button text='A button' on-click='click-action'></button>
        </vertical>
      </horizontal>
    </list>
  </horizontal>
</vertical>
```
```csharp
using BeatSaberMarkupLanguage.Parser;
using BeatSaberMarkupLanguage.ViewControllers;

public class TestViewController : BSMLResourceViewController
{
    public override string ResourceName => "Path.To.Resource.example.bsml";

    [UIParams] private BSMLParserParams parserParams;

    [UIAction("click-action")]
    public void ClickedAction() => Logger.log.Info($"yeet");
}
```
This example will display a list container with different elements

![](https://i.imgur.com/6ONngKx.png)