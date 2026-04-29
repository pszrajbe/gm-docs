##### Import an Intergraph GRD File {#t367247 .heading5}

On the **Grid** tab, in the **Study Area** panel, click **Import**.

GRD files (*.grd* extension) contain grid data in a format used by
Intergraph Corporation. Coordinate and projection information is
supplied by a Design file (*.dgn* extension) referenced in the file
header. If, for some reason, the Design file cannot or should not be
used, the coordinate and projection information can be supplied by a
Coordinate System File (CSF).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Non-square cells are not
supported.

### Inputs {#inputs .heading3}

In the first screen of the **[Import
Wizard](importfile-details.htm "Import Files Overview"){#h367430
.jumptemplate target="_self"}**, specify the file(s) to be imported.
Files in Intergraph GRD format can be imported using either the **Import
single file** or the **Import multiple files** options.

If, when importing a single file, the Design file cannot be read or
found, **Coordinate System File Browse** is enabled. Browse to, and
select, the file containing coordinate system information (either .dgn
or .csf) for the file being imported.

The order in which the associated DGN or CSF file is found is as
follows.  First, the system will look for a DGN file using the path
contained in the GRD file header.  If this file is not available, it
will next check for the DGN file specified in the GRD header, but will
look in the folder of the GRD file selected for import.  Next, the
system will look for a DGN file that is the same name as the GRD file in
the folder of the GRD file selected for import.  Finally, the system
will look for a CSF file the same name as the GRD file in the folder of
the GRD file selected for import.  If all of these checks fail, the
**Coordinate system file** text box will be left blank, prompting the
user to manually specify the coordinate system file.

If, when importing multiple file, a problem is encountered with the
Design file(s), a prompt will appear, asking for coordinate system
information. Browse to, and select, the file containing coordinate
system information (either *.dgn* or *.csf*) for the files being
imported.

To import an Intergraph GRD using a CSF, delete the Design file, then
define a CSF file and save it with the same name, and in the same
folder, as the GRD file. Refer to GeoMedia Desktop User Documentation
for information on defining a CSF file.

No additional user inputs are required to import (a) grid file(s) in
Intergraph GRD format.
