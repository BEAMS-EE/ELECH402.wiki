### Export Gerber files
Once you're satisfied with your board, all you need to do is export some files for the printing process.

Go to `Files > Fabrication Outputs > Gerber Files`
In the setup, choose the following settings:
- Units: Millimeters
- Format: 4:4
- Layers: plot the following:
  - GTO (Top Overlay)
  - GBL (Bottom Layer)
  - GM1 (Mechanical 1) if you defined a contour for the board

You also need to export the holes.
Go to `Files > Fabrication Outputs > NC Drill Files` and choose the same precision as for the Gerber file (millimeters and 4:4).
The resulting file is a  `.txt` in the project folder.
