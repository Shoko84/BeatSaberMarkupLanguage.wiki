# Description
Adds a checkbox _(boolean)_ for the `Mods settings`, should be only used for settings purposes.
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
public class ExampleSettingsController : PersistentSingleton<ExampleSettingsController>
{
    public override string ResourceName => "Path.To.Resource.example.bsml";

    [UIValue("cool-switch")]
    private bool coolSwitch = true;

    [UIAction("#apply")]
    public void OnApply()
    {
        Logger.log.Info($"cool-switch value applied, now: {coolSwitch}");
    }
}
```
This example shows how you can display a boolean component in the `Mods settings` panel.