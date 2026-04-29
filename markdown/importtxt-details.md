##### Import a TXT Grid File {#t367254 .heading5}

On the **Grid** tab, in the **Study Area** panel, click **Import**.

A file in TXT format is a tab-delimited grid of ASCII data values having
the ".txt" extension. A CSF (Coordinate System File having extension
*.csf*) of coordinate system information for the data must also be
available.

There is no geographic information explicitly contained in a TXT file.
The geographic location of each data value is derived from a combination
of the position of that value in the grid of values, the coordinate
system defined by the associated CSF, and the tie-point and cell
resolution information input by the user. The tie-point is the reference
point used to correctly place the imported grid layer within the
workspace.

### Inputs {#inputs .heading3}

ASCII TXT files must be imported using the **Import single file**
option. Both a **Source file** and **Coordinate System File** must be
specified. Clicking **Next** brings up an intermediate dialog box that
requires user input before proceeding with the import process.

The TXT Input data dialog box displays the name of the file being
imported and the coordinate system type defined in the CSF. To view more
information about the coordinate system, click **Details**.

The user must specify:

- whether the data is in fixed point or floating point format;
- the values and units of the X and Y coordinates of the tie-point;
- the [location of the
  tie-point](tie_point_definitions.htm "Tie-point Definitions"){#h367812
  .jumptemplate target="_self"} cell within the grid of values (click
  the tie-point icon ![](o367831.png){#f367831
  .hgdalloutputslinkedgeomediatemplate height="15" width="15" vspace="0"
  hspace="0" align="bottom" border="0"} and, in the resulting window,
  click to place the red point - upper left corner is usually default);
- the location of the tie-point within the cell (click the tie-point
  icon ![](o367831.png){#f367831_1 .hgdalloutputslinkedgeomediatemplate
  height="15" width="15" vspace="0" hspace="0" align="bottom"
  border="0"} and, in the resulting window, click to place the red
  point - upper left corner is usually default);
- the magnitude and units of cell resolution.

When all the necessary information has been entered, **OK** is enabled.
Clicking this button starts the import, and advances to the second
screen of the **[Import
Wizard](importfile-details.htm "Import Files Overview"){#h367430
.jumptemplate target="_self"}**.
