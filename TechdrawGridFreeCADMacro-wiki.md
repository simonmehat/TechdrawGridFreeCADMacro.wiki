Welcome to the TechdrawGridFreeCADMacro wiki!

# How to use TechdrawGridFreecadMacro ??

This macro allow us to create a arch grid, composed of cosmetic line, on a techdraw view. There is 2 different macro with must use together.

* __Create_origine.py__ allow, in 3D space, to create 3D box element (which is use to place the grid correctly in the 3D view) and a spreadsheet (which containt the coordinates of each line of the grid)
* __Grid_on_techdraw.py__ use to create a grid on the 3D view

## Use this macro

1. In 3D space, run __Create_origine.py__ : 2 element will be create in the treeview (origin and grid)
2. In 3D space, place origin box bottom left of your model, behind the marker.
3. Select and enter in the spreadsheet "Grid" (with double-click), Modify/Add/Remove value (columne 1 : label of horizontal line, columne 2 : Global position of horizontal line, columne 3 : label of vertical line, columne 4 : Global position of vertical line). _The label must be an only alphabetical letter, or a number under 50._ 