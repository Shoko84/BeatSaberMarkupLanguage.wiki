# Description
Adds a slider for the `Mods settings`, should be only used for settings purposes.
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
  <slider-setting text='IQ' min='0' max='220' increment='5' value='iq-value' integer-only='true' formatter='format' />
</scrollable-settings-container>
```
```csharp
public class ExampleSettingsController : PersistentSingleton<ExampleSettingsController>
{
    public override string ResourceName => "Path.To.Resource.example.bsml";

    [UIValue("iq-value")]
    private int iqValue= 120;

    [UIAction("#apply")]
    public void OnApply()
    {
        Logger.log.Info($"iq-value value applied, now: {iqValue}");
    }
}
```
This example shows how you can display a slider component in the `Mods settings` panel.