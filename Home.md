I have tested this in Part and PartDesign. I get good results in Arch but it seems to depend on how the model was built, I think it will require some different rules.

If you have objects you don't want to get processed or viewed, place them in a Part container and hide the container (with the space bar).

Vision_5 has a new page edit mode. This features multiple pages of visibility setting. The settings are saved with the model. I used the pointsize fractional digits to store data. This works out very well considering the macro uses the points as control points during an edit. So I do modify pointsize between 1.00 and 1.20, I don't think you will be able to notice. The way paging works is progressive, what is hidden on page 1 will be added to the next page, there are 19 pages.
As an example of usage: We have a ship and we want to change something in a stateroom. We might hide the hull, engines, props, windows on page 1 and other walls,doors on page 2, if there are other objects in the view then hide them in page 3 ect.......

Also new is the "Shaded/Flatline mode", nice to see those lines or not.

I will work on some videos and getting this in the addon manager. I will also work on docs.

Explanation of buttons (going down the tool bar)(see pic)
"Exit Macro", Click to exit the macro.
Sketch: (only enabled while in sketcher)
"2D/Back", this will take you back to the prior view or show you a 3D view. See 3D sketching below.
"Inventor", the Navigation mode changes to OpenInventor, this will allow 3D model rotation while in Sketcher. Click the button again to return to the prior navigation mode.
"Close button", use this to exit sketch mode.
Global: ( these settings are very useful to see thru solids when sketching)
"Vis=100", set visibility of the entire model to 100%, this is full solid. (this is FreeCAD default)
"Vis=50", set the visibility of the entire model to 50%.
"Vis=5", set the visibility of the entire model to 5%.
"Shaded/Flatlines", sets the entire model to Shaded or FlatLines mode.
Single:
"Vis=100", set visibility by mouse selection, toggle to return to normal face/line edit.
"Vis=50", set visibility by mouse selection, toggle to return to normal face/line edit.
"Vis=5", set visibility by mouse selection, toggle to return to normal face/line edit.
Page Edit: (set to View mode to do a normal face/line edit)
"View #" toggles between Edit and View mode. Edit mode allows the mouse to select objects, when selected the objects will turn to control points, the control points can be selected to return the object to the previous state. If the object is set to control points and Edit mode is changed to View mode then the object will be hidden.
"Suppress" toggles between hidden (suppress) and Wireframe mode.
"Object" toggles between object and Part selection. If Part is selected then the entire part will turn to control points.
"Next" changes to the next view page.
"Prev" changes to the previous view page.
"Reset#" Will reset the current page and all the higher numbered pages to the default (solid and visible) .

View RES:
"High" Set the deviation to high resolution.
"Med" Set the deviation to med resolution. (this would be FreeCAD default).
"Low" Set the deviation to low resolution. (faster update for complex models).
Extra:
"Focus tree", this will keep the tree in focus when a sketch is opened, normally the combo panel would change to "Task view" and this will override. This is very useful to when looking thru multiple sketches.

"3D View Sketch":
If you want to sketch in 3D it is best to set these Preferences-Sketcher-Display. I suggest you set #1 in FreeCAD all the time.
1) Edit-Preferences-Sketcher-Display-"Hide all objects that depend on the sketch", turn this off and click on "Apply to existing sketch", do this to all your models if you don't see the model while sketching.
2)All others in Visibility-Automation, turn off.
3) If you close a sketch and some objects hide then setting "Edit-Preferences-Sketcher-Display-Visibility Automation" can fix this issue. This settings are more refined in version 0.19 and above.
4) If you want to see your model update in the 3D view, Sketcher "Auto update" needs to be turned on.

"Color All":
This will set all objects to random colors. Don't use this if you want to keep your current color scheme. This can be very helpful if you are importing an STL made up of many objects and they are all the same color, this will put a color on each object.



When "Sketch 3D" is enabled and you open a sketch you will enter Sketcher and the prior working (3D) view will stay the same. The sketch can be edited in 3D or if you click on the 2D/Back button you can go to a 2D view, or back and forth with additional 2D/Back presses.
While in Sketcher if you press the "inventor" button you will be able to rotate the model in 3D mode while in Sketcher, be aware that while in this rotation mode you cannot edit the sketch, you will need to exit inventor mode by pressing "inventor" once again. This takes some getting used to.

Additional techniques on using Page View/Edit .
Example #1:
Edit an engine room bolt hole and periscope eye-piece inside a submarine. Enter "Edit mode" and use page 1 to hide the main hull and page 2 to hide the secondary hull. Now on page 3 lets hide a couple walls. Now that we see the engine room, find the flange and hide the attached pipe on page 4, now exit "Edit mode" and modify the hole size.
Next we want to view the middle of the sub so lets go back into "Edit mode" and back up to page 3, click Reset which will bring the engine room objects back to view but keep page 1 & 2 hidden (the hulls), lets zoom into the control room and exit "Edit mode" to modify the periscope, were done. We can view our changes and go to previous pages to restore the model to full view.

Edit mode:
1) In Edit mode no lines or faces can be selected, mouse activity is taken over to allow the user to select objects.
2) The control points are the same color as the object selected so if you have many objects close together they can be distinguished by color.
3) Since the mouse selection of an object is a toggle, a solid to hidden to wireframe might take an extra selection of the object, a double click.
4) Edit mode will automatically be exited if you open a sketch.
5) The reset button labeled "Reset#1+" meaning is: Reset to solid page #1 and all higher numbered pages.
6) The View/Edit button is a slight different color to denote that it is the control button.
7) The suppress and object buttons can be changed at any time while editing so you can actively change to wireframe or select an entire Part.

View mode:
1) By clicking on "Prev" after landing on page #1 is a full solid mode, the View and Reset button will change text to "View All".
2) View mode is the standard mode for FreeCAD so the mouse works as it normally would to select lines and faces.

Additional features:
1) Sometimes while zoomed in you want to clear the current mouse selection highlight (FreeCAD is selecting faces), you can double click on any of the buttons in the "Single" section to clear the selection.
2) If you have objects you don't want see like an image plane, these objects can be placed in a Part container and hidden (with the space bar), Vision_5 does not change the visibility of Part containers, just the objects in container.
