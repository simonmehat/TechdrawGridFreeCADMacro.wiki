
Welcome to the TechdrawGridFreeCADMacro wiki!

# How to use TechdrawGridFreecadMacro ?

This macro allows us to create an arch grid, composed of cosmetic lines, on a techdraw view. There are 2 different macro with must use together.

* __Create_origine.py__ allows, in 3D space, to create 3D box element (which is used to place the grid correctly in the Techdraw view) and a spreadsheet (which contains the coordinates of each line of the grid)
* __Grid_on_techdraw.py__ use to create a grid on the 3D view

## Use this macro

1. In 3D space, run __Create_origine.py__ : 2 elements will be created in the treeview (origin and grid)
2. In 3D space, place the origin box bottom left of your model, behind the marker.
3. Select and enter in the spreadsheet "Grid" (with double-click), Modify/Add/Remove value
 (column 1 : label of the horizontal line, column 2 : Global position of the horizontal line, column 3 : label of the vertical line, column 4 : Global position of the vertical line). _The label must be an only alphabetical letter or a number under 50._ 
4. Go on the techdraw workbench, create a sheet,  place your 3D view at the top, and create a view on the sheet which contains the element that you want to see __AND__ in the original box.
5. Go to the page, select the view, and run __Grid_on_techdraw.py__

## A video tutorial

A video tutorial is available :
[Use TechDrawGridMacro.webm](https://github.com/simonmehat/TechdrawGridFreeCADMacro/blob/main/Grid%20macro%20tutorial.webm)

-----------------------
# To know before completing this macro :
## 10000 line length problem :

In Freecad, you can't draw cosmetic lines longer than 10 000 mm. In this case, to create a long line, you must create a succession of lines smaller than 10 000 mm. In this macro, a function checks if the line is taller than 10 000 mm, if it's True, the function draws several little lines.  

------------------------------
# Improve the Architectural Drawing on FreeCAD
* Find a way to change the style of the grid line, in particular, to change the space between dot and dash. More resources on : 
    * https://github.com/FreeCAD/FreeCAD/issues/9230
    * https://forum.freecad.org/viewtopic.php?p=674462&hilit=Dot+dash+line+style#p674462
    * https://forum.freecad.org/viewtopic.php?p=517751&hilit=line+dash+dot+style#p517751
    * https://forum.freecad.org/viewtopic.php?p=675972#p675972
* Find a way to add a hatch on the techdraw view, not only on the face but also between a list of points. More resources on : 
    * https://wiki.freecad.org/TechDraw_GeometricHatch
* Resolve the problem that sometimes, the element on tech draw view has no face 
------------------
# Improvement of this macro
* Classe Dimension in a folder in Treeview
* Create the grid in 3D : see makecosmeticline3D() function ??
* Add function to update the grid (after grid coordinate change)
* Add also Level
* allow to add grid even if element (like dimension or hatch) is already create

