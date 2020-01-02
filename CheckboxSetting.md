# Description
Displays a checkbox

_Mainly used as a settings component for the `Mods settings` but it can be used in a regular panel as well_
# Tag Aliases
- `checkbox-setting`
- `checkbox`
# Components
- [LayoutElement]
- [RectTransform]
- [TextMeshProUGUI]
- [GenericSetting]
# Example Usage
`example.bsml`
```xml
<scrollable-settings-container>
  <checkbox-setting text='Beautiful checkbox' value='beautiful-checkbox'></checkbox-setting>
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

    [UIValue("beautiful-checkbox")]
    private bool beautifulCheckbox = true;

    [UIAction("#apply")]
    public void OnApply() => Logger.log.Info($"beautiful-checkbox value applied, now: {beautifulCheckbox}");
}
```
This example shows how you can display a checkbox in the `Mods settings` panel.

![](https://i.imgur.com/A0qjeE7.png)