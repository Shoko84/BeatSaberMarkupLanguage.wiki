# Description
A string component used for the `Mods settings`, should be only used for settings purposes.
# Tag Aliases
- `string-setting`
# Components
- [LayoutElement](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/LayoutElement-Properties)
- [RectTransform](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/RectTransform-Properties)
- [StringSetting](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/StringSetting-Properties)
# Example Usage
`example.bsml`
```xml
<scrollable-settings-container>
  <string-setting text='Nice text' value='nice-text'></string-setting>
</scrollable-settings-container>
```
```csharp
using BeatSaberMarkupLanguage.Attributes;
using BeatSaberMarkupLanguage.Parser;

public class ExampleSettingsController : PersistentSingleton<ExampleSettingsController>
{
    public override string ResourceName => "Path.To.Resource.example.bsml";

    [UIValue("nice-text")]
    private string niceText = "Some text";

    [UIAction("#apply")]
    public void OnApply() => Logger.log.Info($"nice-text value applied, now: {niceText}");
}
```
This example shows how you can display a string component in the `Mods settings` panel.

![](https://i.imgur.com/nyM6CoF.png)