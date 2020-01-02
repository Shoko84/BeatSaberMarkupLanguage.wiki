# Description
Displays a generic container with a Leaderboard style applied by default
# Tag Aliases
- `leaderboard`
# Components
- [Leaderboard](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/Leaderboard-Properties)
- [RectTransform](https://github.com/monkeymanboy/BeatSaberMarkupLanguage/wiki/RectTransform-Properties)
# Example Usage
```xml
<vertical child-control-height='false'>
  <horizontal bg='panel-top' pad-left='15' pad-right='15' horizontal-fit='PreferredSize'>
    <text text='Leaderboard' align='Center' font-size='8'/>
  </horizontal>
  <leaderboard>
    <vertical>
      <horizontal pad-top='2' pad-bottom='5'>
        <text text='Senseless ranking' bold='true' align='Center'/>
      </horizontal>
      <horizontal pad-left='-9'>
        <text text='#1 - Me' align='Left'/>
      </horizontal>
      <horizontal pad-left='-6'>
        <text text='#2 - Me again' align='Left'/>
      </horizontal>
      <horizontal pad-left='-6'>
        <text text='#3 - No idea' align='Left'/>
      </horizontal>
      <horizontal pad-left='-3'>
        <text text='#4 - Anonymous' align='Left'/>
      </horizontal>
      <horizontal pad-left='-3'>
        <text text='#5 - Guest1' align='Left'/>
      </horizontal>
      <horizontal pad-left='-3'>
        <text text='#6 - Guest2' align='Left'/>
      </horizontal>
      <horizontal pad-left='-3' pad-bottom='2'>
        <text text='#7 - Guest3' align='Left'/>
      </horizontal>
    </vertical>
  </leaderboard>
</vertical>
```
This example will display some texts inside a leaderboard element.

![](https://i.imgur.com/5nxtrXF.png)