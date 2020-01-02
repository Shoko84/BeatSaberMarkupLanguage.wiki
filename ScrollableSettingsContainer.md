# Description
Displays a scrollable container.

_Mainly used as a settings component for the `Mods settings` but it can be used in a regular panel as well_
# Tag Aliases
- `scrollable-settings-container`
# Components
- [ContentSizeFitter](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/ContentSizeFitter-Properties)
- [HorizontalOrVerticalLayoutGroup](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/HorizontalOrVerticalLayoutGroup-Properties)
- [LayoutElement](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/LayoutElement-Properties)
- [LayoutGroup](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/LayoutGroup-Properties)
- [RectTransform](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/RectTransform-Properties)
# Example Usage
```xml  
<scrollable-settings-container>
  <!--.. whatever settings components you want inside ..-->
  <bool-setting text='Cool switch' value='cool-switch'></bool-setting>
  <string-setting text='Nice text' value='nice-text'></string-setting>
</scrollable-settings-container>
```
This example shows how you can display a scrollable settings container in the `Mods settings` panel.