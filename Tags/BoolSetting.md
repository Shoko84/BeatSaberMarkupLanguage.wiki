# Description
Displays a list with `On` and `Off` values

_Mainly used as a settings component for the `Mods settings` but it can be used in a regular panel as well_
# Tag Aliases
- `bool-setting`
# Components
- [LayoutElement](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/LayoutElement-Properties)
- [RectTransform](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/RectTransform-Properties)
- [BoolSetting](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/BoolSetting-Properties)
# Example Usage
`example.bsml`
```xml
<scrollable-settings-container>
  <bool-setting text='Cool switch' value='cool-switch'></bool-setting>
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

    [UIValue("cool-switch")]
    private bool coolSwitch = true;

    [UIAction("#apply")]
    public void OnApply() => Logger.log.Info($"cool-switch value applied, now: {coolSwitch}");
}
```
This example shows how you can display a boolean component in the `Mods settings` panel.

![](https://i.imgur.com/Mc9eivZ.png)