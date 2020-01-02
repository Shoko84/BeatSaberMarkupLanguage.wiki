# Description
Displays a generic container. For a scrollable container, please look at ScrollableSettingsContainer

_Mainly used as a settings component for the `Mods settings` but it can be used in a regular panel as well_
# Tag Aliases
- `settings-container`
# Components
- [ContentSizeFitter](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/ContentSizeFitter-Properties)
- [HorizontalOrVerticalLayoutGroup](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/HorizontalOrVerticalLayoutGroup-Properties)
- [LayoutElement](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/LayoutElement-Properties)
- [LayoutGroup](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/LayoutGroup-Properties)
- [RectTransform](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/RectTransform-Properties)
# Example Usage
# Example Usage
`example.bsml`
```xml  
<settings-container>
  <!--.. whatever settings components you want inside ..-->
  <bool-setting text='Cool switch' value='cool-switch'></bool-setting>
  <string-setting text='Nice text' value='nice-text'></string-setting>
</settings-container>
```
```csharp
using BeatSaberMarkupLanguage.Attributes;
using BeatSaberMarkupLanguage.Parser;

public class ExampleSettingsController : PersistentSingleton<ExampleSettingsController>
{
    public override string ResourceName => "Path.To.Resource.example.bsml";

    [UIValue("cool-switch")]
    private bool coolSwitch = true;

    [UIValue("nice-text")]
    private string niceText = "Some text";

    [UIAction("#apply")]
    public void OnApply() => Logger.log.Info($"nice-textvalue applied, now: {niceText}");
}
```
This example shows how you can display a generic settings container in the `Mods settings` panel.

![](https://i.imgur.com/LRbTFEB.png)