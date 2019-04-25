From the KiCad project dashboard, open the PCB layout editor using the button looking like PCB traces, or by opening the `.kicad_pcb` file on the left.

## Import components from the schematic
Go to `Tools > Load Netlist...`, then accept to import the footprints you want to place.
Whenever you changed something in the schematic, you can update the PCB in `Tools > Update PCB from schematic...`


## Format the board
You need to set the outlines of the board in order to know the area available for your components.
This step can be done before or after placing and routing the components.
However, for the labs, you are advised to do it beforehand to make sure you respect the maximum dimensions.

The outlines have to be drawn on the `Edge.Cuts` layer, so select it first in the rightern layer manager.
Then draw a shape around your design using graphic lines ![kicad_pcb_polygon](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH402/images/kicad_pcb_polygon.png)


## Place the components


## Route the components


## Ground plane


## How to update a footprint
You can update it from the schematic, then simply go to `Tools > Update PCB from schematic...`


## How to change a footprint from the PCB view
You can double click a footprint to display its properties.
In the first tab, you can edit the footprint, either of this component only, or of all similar components, by clicking the `Change Footprint` button.