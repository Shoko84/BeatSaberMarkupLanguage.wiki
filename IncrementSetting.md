# Description
Displays an incrementable float or integer value
# Tag Aliases
- `increment-setting`
# Components
- [LayoutElement]
- [RectTransform]
- [TextMeshProUGUI]
- [GenericSetting]
- [IncrementSetting]
# Example Usage
`example.bsml`
```xml
<scrollable-settings-container>
  <increment-setting text='Increment value' value='increment-comp' increment='23.69' min='-49.34' max='287.72' />
</scrollable-settings-container>
```
```csharp
using BeatSaberMarkupLanguage.Attributes;
using BeatSaberMarkupLanguage.Parser;

public class ExampleSettingsController : PersistentSingleton<ExampleSettingsController>
{
    public override string ResourceName => "Path.To.Resource.example.bsml";

    [UIParams]
    private BSMLParserParams parserParams;

    [UIValue("increment-comp")]
    private float incrementComp = -2f;

    [UIAction("#apply")]
    public void OnApply() => Logger.log.Info($"beautiful-checkbox value applied, now: {incrementComp}");
}
```
This example shows how you can display a incrementable float value in the Mods settings panel.

![](https://i.imgur.com/iawMUur.png)