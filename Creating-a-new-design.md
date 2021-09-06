## This guide assumes that you have set up AVL Interface by pointing it to avl.exe

1. Click on 'New File' in the top left corner. This will prompt you for the name of your design. We will call our airplane 'Walkthrough'. 

2. This will create initial wing and horizontal tail sections. 
![](https://i.imgur.com/zzqlEyE.png)

The left 'Aircraft' column shows all the files or aircraft that you have opened. If you have multiple open, clicking between them will change the active aircraft in the design tab.

The 'Aircraft Design' tab in the middle is where we will focus for this part of the tutorial. 

In the top left is an image of the flight surfaces as currently designed. The lines inside the surfaces are the lattice paneling that the system sees. the buttons under the image allow the user to pick different standard views, or rotate the view that is selected. 

Below the image are the reference numbers. This starts to be where familiarity with AVL is helpful. All other numbers used by AVL in calculations are unitless, and references to what is entered here. The most important two are `Sref`, for the reference wing area, and the `X C.G.` location, which is used for moment calculations. We can set `Sref` from the 'Surface' design panel later, but is very important that these numbers be correct **before** running any analysis. 

The right side of the tab page has the tools we will use to edit the design of the aircraft. We have the aircraft's name at the top, with some helpful file operation buttons below. 
* Save - Saves the design as-is to the filename
* Save As - Opens a prompt that allows you to save with a different file name
* Revert To Original - Reverts all changes to what the file was when you opened it. When you open a file, a copy is saved as a backup, and this allows you to revert all your changes back to that. This is helpful because running any analysis requires you to save the file first, so this helps you to start over.
* Close Aircraft - Closes this aircraft
* Add New Surface - Creates a new lifting surface and adds to the aircraft. This shows up as a new 'Surface' element below

3. Editing Surfaces
This is a set of 3 tabs that each describe a 'surface' of the aircraft. Let's start with the 'Wing' Surface.

### First page is surface-wide options.
![](https://i.imgur.com/hjAUkn2.png)
Please refer to AVL's documentation for most of these, but most of the time you wont be editing any of these values. The reference numbers on the right side are calculated from the sections that we will cover next, and the 'Set Reference' button takes the dimensions of this surface and sets them to the reference dimensions of the aircraft. If you click the 'Delete Surface' button, it will ask you if you are sure before deleting.

### The second tab is where we edit the surface.
![](https://i.imgur.com/qZAA3b1.png)
In AVL, each surface is broken into 'sections' which are defined by the parameters of the beginning ('root') and ending ('tip') airfoils, and linearly interpolates between them. In our example, we have a single section, beginning at coordinates (0,0,0) with a chord of 12. The end of this section is located at (0,20,0) with a chord of 12. This means that the section has no sweep since the x coordinates are the same, no dihedral since the z coordinates are the same, and no taper because the chord is the same. The section is automatically mirrored across the centerline axis, so we have a total wingspan of 40. This will come up later, but as we add sections, the ending airfoil of one will be the beginning airfoil of the next section. If you want to do a disjoint or stepwise surface, you should make a separate surface and align the coordinates that way.

Lets go ahead and change the Y-Coordinate of the tip section to be 40 instead of 20.
![](https://i.imgur.com/5MDCSYw.png)
You will notice that the section you are editing has been highlighted in the image window to help visualize. The wing has also changed to reflect our new span of 80 units. Next lets add a new section, click 'New Section', then click 'yes' on the dialog box.

![](https://i.imgur.com/kdGkJA0.png)
A new section is added to the surface, and highlighted in the image. You will also notice in the 'Section' tab, the left side now shows the airfoil that was the tip of the previous section is the root of this section, while a third airfoil has been created as this section's tip at coordinates (0,50,0). 

Maybe we want some taper and polyhedral. Where it says 'Section 2', lets make the chord = 6, X-location = 4, and Z-location = 3. 

![](https://i.imgur.com/plpPMXf.png)
You will see the image change to reflect the new surface geometry. Take a look at the different aircraft views to see the polyhedral better. You will also see that the 'Previous Section' button is available, which allows you to move between the sections to edit their parame5ters as you want. There is also a 'Delete Section' in case you want to remove a section. If you delete an inside section, it really just deletes the tip airfoil, so it will merge the next section's tip with the current root. 