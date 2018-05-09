## Creation and modification of the board

### Add a PCB to the project
You have two choices:
1) The fast and later-way-harder-way:
- On the left hand side, select `Projects` to show the panel.
- The  Right click on your project > `Add new to project` > `PCB`

2) The slower but way-easier-way:
- On the left hand side, select `Files` to show the panel.
- On the bottom of the panel, select `PCB Board Wizard...` and apply the project's guidelines.

For the H402 project, board size: 7cmx7cm (2756mil x 2756mil)

For the H314 project, board size: 5cmx5cm (1968mil x 1968mil)

For H402 and H314 projects:
- Through-hole components
- One track between two adjacent pads
- Minimum track size: 20mil
- Minimum Clearance: 30mil

### Import the changes from the schematics
First save your project, then go to `Design` > `Import Changes from <your project name>`.
If you see an error stating "Cannot locate Document", you probably forgot to save your project.

In the newly opened window, select all the components you want to add to you board.
In particular, you may want to deselect `Room`.

After that, click `Execute Changes` and move everything on the big black box.

If you still see a big red rectangle, it means you did not remove the room as advised. Delete it.



### Modify the size and shape of the board
First get in `View > Board Planning Mode`, then in `Design > Edit Board Shape`.


### Ground plane
In the toolbar, select `Place Polygon Plane` ![polygon-plane](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH402/polygon-plane.png). Set it to solid, connect it to net `GND` and route it on the bottom layer.
After closing the window, you can place all the vertices with a left click and close the shape with a right click.

If you want to update it, you can go in `Tools > Polygon Pours > Repour`.

If you ever want to hide the polygon for a while, you can do so by _shelving_ it.
Select it, then go in `Tools > Polygon Pours > Shelve 1 Polygon(s)`. You can restore it in the same menu.

### Change rules
All the rules can be changed in `Design > Rules...`

### Embedded Board Array
TODO

## Placement and routing
During our projects, we will only route on the **bottom layer** which default colour is blue.
If at any point, your traces are not blue, you are probably using the wrong layer.
To route on the bottom layer, simply select it at the bottom of the Altium window.

### Change the layer of a track
Right click on a track, then go to `properties` and change the layer.

### Select multiple tracks
`Edit > Find Similar Objects`, then select one of the tracks you want and set the search criteria.

### Write stuff on the board
If you want add indications on the board, write them on the silk layer.

### Auto-route a layer
When you want to auto-route all the nets, you may need to change the routing profile to use only the relevant layers.

Go in `Auto-route > All...`, then click the `Edit Layer Directions ...` button. There, you can set the top layer to `not used`.

### Change tracks width
1) For tracks already routed: In track's properties.

2) While routing: `Shift + W`

Note that you can only interactively change the width in the range set in the design rules.

### Change the design rules
`Design > Rules...`

Some interesting rules are set in `Routing > Width > Width` and `Electrical > Clearance > Clearance`.

### Change distance units
`Q`