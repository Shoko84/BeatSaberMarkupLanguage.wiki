# Properties
- select-cell<br>Value: `UIAction(TableView,int)`<br>Descrption: Runs on cell click. `TableView` is the tableview object and `int` is the index of the cell.
- visible-cells<br>Value: `float`<br>Descrption: Sizes container to show this many cells
- cell-size<br>Value: `float`<br>Descrption: Size of one cell
- id<br>Value: `string`<br>Descrption: id is required to use `id#PageUp` and `id#PageDown` events
- list-width<br>Value: `float`<br>Descrption: Width of list, only relevant for vertical lists
- list-height<br>Value: `float`<br>Descrption: Height of list, only relevant for horizontal lists
- expand-cell<br>Value: `bool`<br>Descrption: Expands cell text components to avoid text cutoff
- list-style<br>Value: `ListStyle`<br>Description: List style options at bottom
- list-direction<br>Value: `TableType`<br>Description: `Horiztonal` or `Vertical`

# List Styles
- List<br>Generic list with text, subtext, and an icon
- Box<br>Looks like the song pack selection boxes with text being the text under, subtext being the selected text, and icon obviously being the icon.
- Simple<br>Just text, subtext and icon values are ignored.
