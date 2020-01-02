# Description
A keyboard modal that can be opened up with UI events
# Tag Aliases
- `modal-keyboard`
# Components
- [Backgroundable]
- [ModalKeyboard]
- [ModalView]
- [RectTransform]
# Example Usage
`example.bsml`
```xml
<bg>
  <vertical child-control-height='false'>
    <horizontal bg='panel-top' pad-left='15' pad-right='15' horizontal-fit='PreferredSize'>
      <text text='Modal keyboard' align='Center' font-size='8'/>
    </horizontal>
    <horizontal horizontal-fit='PreferredSize'>
      <button text='Click me!' click-event='show-new' />
    </horizontal>
    <modal-keyboard show-event='show-new' hide-event='close-modal' click-off-closes='true' value='modal-kb-value'/>
  </vertical>
</bg>
```
```csharp
using BeatSaberMarkupLanguage.Attributes;
using BeatSaberMarkupLanguage.Parser;
using BeatSaberMarkupLanguage.ViewControllers;

public class TestViewController : BSMLResourceViewController
{
    public override string ResourceName => "Path.To.Resource.example.bsml";

    [UIParams]
    private BSMLParserParams parserParams;

    [UIValue("modal-kb-value")]
    private string modalKbValue = "Usable for settings! (but Text is already using it)";
}
```
This example shows how you can open a keyboard modal.

![](https://i.imgur.com/Y7E0QDV.png)