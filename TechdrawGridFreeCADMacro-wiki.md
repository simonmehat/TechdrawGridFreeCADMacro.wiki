Welcome to the TechdrawGridFreeCADMacro wiki!

# How to use TechdrawGridFreecadMacro ??

This macro allow us to create a arch grid, composed of cosmetic line, on a techdraw view. There is 2 different macro with must use together.

* __Create_origine.py__ allow, in 3D space, to create 3D box element (which is use to place the grid correctly in the Techdraw view) and a spreadsheet (which containt the coordinates of each line of the grid)
* __Grid_on_techdraw.py__ use to create a grid on the 3D view

## Use this macro

1. In 3D space, run __Create_origine.py__ : 2 element will be create in the treeview (origin and grid)
2. In 3D space, place origin box bottom left of your model, behind the marker.
3. Select and enter in the spreadsheet "Grid" (with double-click), Modify/Add/Remove value
 (columne 1 : label of horizontal line, columne 2 : Global position of horizontal line, columne 3 : label of vertical line, columne 4 : Global position of vertical line). _The label must be an only alphabetical letter, or a number under 50._ 
4. Go on techdraw workbench, create a sheet, create a view on the sheet which contain element that you want to see __AND__ the origine box.
5. Go in the page, select the view and run __Grid_on_techdraw.py__

## A video tutorial

-----------------------
# To know before complete this macro :
## 10000 line lenght problem :

In freecad, you can't draw cosmetic line longer than 10 000 mm. In this case, to create long line, you must create a succession of lines smaller than 10 000mm. In this macro, a function check if the line is taller than 10 000mm, if it's Trus, the function draw several little lines.  

------------------------------
# wish list of FreeCAD Company intergration

* Find a way to change the style of grid line, in particular to change the space between dot and dash. More ressources on : 
    * https://github.com/FreeCAD/FreeCAD/issues/9230
    * https://forum.freecad.org/viewtopic.php?p=674462&hilit=Dot+dash+line+style#p674462
    * https://forum.freecad.org/viewtopic.php?p=517751&hilit=line+dash+dot+style#p517751
    * https://forum.freecad.org/viewtopic.php?p=675972#p675972
* Find a way to add hatch on techdrawview, not only on face but also between list of point
* Resolve the probleme that sometimes, the element on techdraw view has no face 
------------------
# Improvment of this macro
* Classe Dimension in a folder in treeview
* Create the grid in 3D : see makecosmeticline3D() function ??
* Add function to update the grid (after grid coordonate change)
* Add also Level