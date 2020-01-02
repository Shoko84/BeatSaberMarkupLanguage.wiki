# Description
Displays a slider

_Mainly used as a settings component for the `Mods settings` but it can be used in a regular panel as well_
# Tag Aliases
- `slider-setting`
# Components
- [LayoutElement](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/LayoutElement-Properties)
- [RectTransform](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/RectTransform-Properties)
- [SliderSetting](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/SliderSetting-Properties)
# Example Usage
`example.bsml`
```xml
<scrollable-settings-container>
  <slider-setting text='IQ value' min='0' max='220' increment='5' value='iq-value' integer-only='true' />
</scrollable-settings-container>
```
```csharp
using BeatSaberMarkupLanguage.Attributes;
using BeatSaberMarkupLanguage.Parser;

public class ExampleSettingsController : PersistentSingleton<ExampleSettingsController>
{
    public override string ResourceName => "Path.To.Resource.example.bsml";

    [UIValue("iq-value")]
    private int iqValue = 120;

    [UIAction("#apply")]
    public void OnApply() => Logger.log.Info($"iq-value value applied, now: {iqValue}");
}
```
This example shows how you can display a slider component in the `Mods settings` panel.

![](https://i.imgur.com/8B4oDUf.png)