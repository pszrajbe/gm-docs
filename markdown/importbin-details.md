##### Import a Raw Binary (interchange) File {#t367240 .heading5}

On the **Grid** tab, in the **Study Area** panel, click **Import**.

Files in Raw Binary format are binary files having the file extension
\".bin\". These can come from a large number of different sources.
Coordinate system information (either geographic or projection) is
supplied by a separate Coordinate System File (CSF).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Non-square cells are not
supported.

### Inputs {#inputs .heading3}

Raw Binary files must be imported using the **Import single file**
option. Both a **Source file** and **Coordinate System File** must be
specified. Click **Next** to display an intermediate dialog box that
requires user input before proceeding with the import process.

The BIN Input data dialog box displays the name of the file being
imported and the coordinate system type defined in the CSF. To view more
information about the coordinate system, click **Details**.

The user must specify:

- the number of rows and columns in the binary data;
- the number of bytes per pixel and the format of the data (1, 2, or 4
  byte fixed-point, or 4 byte floating-point);
- the byte order (Windows/Intel or Macintosh/Motorola);
- the header size, i.e., the number of bytes to skip before the data
  begins;
- for Band Interleaved files (BIL), the number of scan lines to skip.
  When this parameter is relevant, the header size specifies the offset
  of the first line of the band to be imported;
- the number of non-data bytes at the beginning and/or at the end of a
  line;
- the value designated to mean \"no data available;\"
- the values and units of the X and Y coordinates of the tie-point. (The
  tie-point is the reference point used to correctly place the imported
  grid layer within the workspace);
- the [location of the
  tie-point](tie_point_definitions.htm "Tie-point Definitions"){#h367812
  .jumptemplate target="_self"} within the grid (click the tie-point
  icon ![](o367831.png){#f367831 .hgdalloutputslinkedgeomediatemplate
  height="15" width="15" vspace="0" hspace="0" align="bottom"
  border="0"} and, in the resulting window, click to place the red
  point - upper left corner is usually default);
- the location of the tie-point within the cell (click the tie-point
  icon ![](o367831.png){#f367831_1 .hgdalloutputslinkedgeomediatemplate
  height="15" width="15" vspace="0" hspace="0" align="bottom"
  border="0"} and, in the resulting window, click to place the red
  point - upper left corner is usually default);
- the magnitude and units of cell resolution.

When all the necessary information has been entered, **OK** will be
enabled. Clicking this button starts the import, and advances to the
second screen of the [Import
wizard](importfile-details.htm "Import Files Overview"){#h367430
.jumptemplate target="_self"}. 
