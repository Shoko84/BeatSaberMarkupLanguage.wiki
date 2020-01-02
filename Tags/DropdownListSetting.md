# Description
Displays a dropdown

_Mainly used as a settings component for the `Mods settings` but it can be used in a regular panel as well_
# Tag Aliases
- `dropdown-list-setting`
# Components
- [Button](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/Button-Properties)
- [LayoutElement](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/LayoutElement-Properties)
- [RectTransform](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/RectTransform-Properties)
- [DropDownListSetting](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/DropDownListSetting-Properties)
# Example Usage
`example.bsml`
```xml
<scrollable-settings-container>
  <dropdown-list-setting text='Color stuff' value='list-choice' choices='list-options' />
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
    private List<object> options = new object[] { "Red", "Green", "Blue", "Pink" }.ToList();

    [UIValue("list-choice")]
    private string listChoice = "Green";

    [UIAction("#apply")]
    public void OnApply() => Logger.log.Info($"list-choice value applied, now: {listChoice}");
}
```
This example shows how you can display a dropdown component in the `Mods settings` panel.

![](https://i.imgur.com/CCqXIa4.png)