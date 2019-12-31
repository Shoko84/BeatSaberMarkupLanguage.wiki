# Description
Displays a text
# Tag Aliases
- `text`
- `label`
# Components
- [RectTransform](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/RectTransform-Properties)
- [TextMeshProUGUI](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/TextMeshProUGUI-Properties)
# Example Usage
`example.bsml`
```xml
<vertical child-control-height='false'>
  <horizontal bg='panel-top' pad-left='15' pad-right='15' horizontal-fit='PreferredSize'>
    <text text='Text' align='Center' font-size='8'/>
  </horizontal>
  <horizontal horizontal-fit='PreferredSize' spacing='7'>
    <text id='modified-text' text='Well no'/>
  </horizontal>
  <horizontal horizontal-fit='PreferredSize' spacing='7'>
    <button text='Randomize' on-click='randomize-btn-action' />
  </horizontal>
</vertical>
```
```csharp
public class TestViewController : BSMLResourceViewController
{
    public override string ResourceName => "Path.To.Resource.example.bsml";
    private string[] words = new string[] { "Well yes", "Well no", "Well maybe" }

    [UIParams]
    private BSMLParserParams parserParams;
    
    [UIComponent("modified-text")]
    private TextMeshProUGUI modifiedText;

    [UIAction("randomize-btn-action")]
    private void RandomizeButtonAction()
    {
        modifiedText.text = words[UnityEngine.Random(0, words.Length)];
    }

    [UIAction("#apply")]
    public void OnApply() { }
}
```
This example will display a text randomized when clicking the main button.