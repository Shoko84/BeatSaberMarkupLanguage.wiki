# Description
Displays a list

_Mainly used as a settings component for the `Mods settings` but it can be used in a regular panel as well_
# Tag Aliases
- `list-setting`
# Components
- [LayoutElement](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/LayoutElement-Properties)
- [RectTransform](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/RectTransform-Properties)
- [ListSetting](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/ListSetting-Properties)
# Example Usage
`example.bsml`
```xml
<scrollable-settings-container>
  <list-setting text='Best modders' value='list-choice' choices='list-options' />
</scrollable-settings-container>
```
```csharp
using System.Collections.Generic;
using System.Linq;
using BeatSaberMarkupLanguage.Attributes;
using BeatSaberMarkupLanguage.Parser;

public class ExampleSettingsController : PersistentSingleton<ExampleSettingsController>
{
    public override string ResourceName => "Path.To.Resource.example.bsml";

    [UIValue("list-options")]
    private List<object> options = new object[] { "brian", "Auros", "Kyle", "loliPantsu" }.ToList();

    [UIValue("list-choice")]
    private string listChoice = "brian";

    [UIAction("#apply")]
    public void OnApply() => Logger.log.Info($"list-choice value applied, now: {listChoice}");
}
```
This example shows how you can display a list component in the `Mods settings` panel.

![](https://i.imgur.com/Er21tOD.png)