# Description
Adds a submenu _(modal)_ for the `Mods settings`, should be only used for settings purposes.
# Tag Aliases
- `settings-submenu`
# Components
- [RectTransform](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/RectTransform-Properties)
- [SubmenuText](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/SettingsSubmenu-Properties)
# Example Usage
`example.bsml`
```xml
<scrollable-settings-container>
  <settings-submenu text='Open Submenu' hover-hint='we got hover hints boi'>
    <settings-container>
      <horizontal horizontal-fit='PreferredSize' spacing='5'>
        <text text='Imagine Beat Saber having 360'/>
        <list />
        <text text='° levels'/>
      </horizontal>
      <button text='Back' on-click='back' />
    </settings-container>
  </settings-submenu>
</scrollable-settings-container>
```
```csharp
public class ExampleSettingsController : PersistentSingleton<ExampleSettingsController>
{
    public override string ResourceName => "Path.To.Resource.example.bsml";

    [UIAction("#apply")]
    public void OnApply()
    {

    }
}
```
This example shows how you can display a submenu in the `Mods settings` panel.