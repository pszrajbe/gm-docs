##### Import an ArcGrid Binary (interchange) File {#t367239 .heading5}

On the **Grid** tab, in the **Study Area** panel, click **Import**.

Files in ArcGrid Binary (interchange) format are binary, floating point
files produced by the ArcView Spatial Analyst extension, and having the
file extension \".flt.\" Coordinate system information (either
geographic or projection) is supplied by a separate Coordinate System
File (CSF).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Non-square cells are not
supported.

### Inputs {#inputs .heading3}

Files of type ArcGrid Binary (interchange) must be imported using the
**Import single file** option. Both a **Source file** and **Coordinate
System File** must be specified. Clicking **Next** brings up an
intermediate dialog box that requires user input before proceeding with
the import process.

The FLT Input data dialog box displays information taken from the header
of the import file and from the CSF, and requires further input from the
user, based on knowledge of the data being imported. The dialog displays
the name of the file being imported, the coordinate system type defined
in the CSF, the number of rows and columns, the value used to indicate
\"no data,\" and the X and Y coordinate values of the tie-point. The
tie-point is the reference point used to correctly place the imported
grid layer within the workspace. To view more information about the
coordinate system, click **Details**.

The user must specify:

- whether the data is in fixed point or floating point format;
- the units of the tie-point coordinates;
- the [location of the
  tie-point](tie_point_definitions.htm "Tie-point Definitions"){#h367812
  .jumptemplate target="_self"} within the cell (click the tie-point
  icon ![](o367831.png){#f367831 .hgdalloutputslinkedgeomediatemplate
  height="15" width="15" vspace="0" hspace="0" align="bottom"
  border="0"} and, in the resulting window, click to place the red
  point - upper left corner is usually default);
- the magnitude and units of cell resolution.

When all the necessary information has been entered, **OK** will be
enabled. Clicking this button starts the import, and advances to the
second screen of the [Import
wizard](importfile-details.htm "Import Files Overview"){#h367430
.jumptemplate target="_self"}.
