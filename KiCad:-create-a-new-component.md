Some components are not included in the default libraries.
This page will explain how to create a new one.

## Create a new symbol for the schematic
Open the Symbol Library Editor using ![kicad_create_symbol](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH402/images/kicad_create_symbol.png)

You can either create a new library or select an existing one.
Once you have chosen your library, create a new symbol.

Let's take the example of the *ALD1116* for the next steps.

From the new symbol properties window, set the number of units in the package, two in the case of the ALD1116.

![kicad_ald1116_symbol_properties](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH402/images/kicad_ald1116_symbol_properties.png)

You begin with two labels on top of each other: the component identifier and name. You can select and move them using the `M` key.

Now, you can draw the transistor from scratch or, more cleverly, import the existing model.
To do so, click ![kicad_ald1116_import_symbol](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH402/images/kicad_ald1116_import_symbol.png).
If you don't know where the `.sym` file is located, first select it from the library editor and export it to your working folder, then import it from there.

On the top right of the window, you have a drop down menu that allows you to select the different parts of the component to edit.

Once they're all created, select the pins by double-clicking them and change their number to respect the data sheet assignations.

For example, this is what the part B of the ALD1116 is supposed to look like:
![kicad_ald1116_part_B](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH402/images/kicad_ald1116_part_B.png)

## Create a new footprint for the PCB
Open the footprint editor ![kicad_footprint_button](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH402/images/kicad_footprint_button.png).
You can either draw a new footprint from scratch or import an existing one.
For the ALD1116, we simply want to edit a 2x4 socket.

Load a `PinSocket_2x04_P2.54mm_Vertical` from the library ![kicad_footprint_load_library](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH402/images/kicad_footprint_load_library.png).

You then need to change its pin to reflect what you want to build, i.e. have the first pin top left and increment them counter-clockwise.

![kicad_ald1116_footprint](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH402/images/kicad_ald1116_footprint.png)


When you are satisfied with the result, export the new footprint ![kicad_footprint_export](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH402/images/kicad_footprint_export.png).
You can even create a new library ![kicad_footprint_new_library](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH402/images/kicad_footprint_new_library.png).