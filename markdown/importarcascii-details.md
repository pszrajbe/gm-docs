##### Import an ArcGrid ASCII (interchange) File {#t367238 .heading5}

On the **Grid** tab, in the **Study Area** panel, click **Import**.

A file in ArcGrid ASCII (interchange) format consists of an ASCII text
file containing a TAB-delimited grid of cell values, and having the file
extension \".asc.\" Data values can be either fixed point/integer or
floating point/real. The header section of the file contains placement
and reference information, and is followed by the TAB-delimited data
values. Coordinate system information (either geographic or projection)
is supplied by a separate Coordinate System File (CSF).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Non-square cells are not
supported.

### Inputs {#inputs .heading3}

Files of type ArcGrid ASCII (interchange) must be imported using the
**Import single file** option. Both a **Source file** and **Coordinate
System File** must be specified. Clicking **Next** brings up two
intermediate dialog boxes that require user input before proceeding with
the import process.

Because the file extension \".asc\" is not unique to ArcGrid ASCII
(interchange) files, the File Type(s) Found dialog requires the user to
specify which file format is being imported. Select ArcGrid ASCII
(interchange) and click **OK**.

The ASC Input data dialog box displays information taken from the header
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

When all the necessary information has been entered, **OK** is enabled.
Clicking this button starts the import, and advances to the second
screen of the [Import
wizard](importfile-details.htm "Import Files Overview"){#h367430
.jumptemplate target="_self"}.
