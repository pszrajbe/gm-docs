##### Import a Grid Analysis File {#t367248 .heading5}

On the **Grid** tab, in the **Study Area** panel, click **Import**.

Files in the Grid Analysis native format (extension *.mfm*) that have
been created outside the current workspace can be imported using the
**[Import
Wizard](importfile-details.htm "Import Files Overview"){#h367430
.jumptemplate target="_self"}**. Coordinate system information (either
geographic or projection) is supplied by a separate Coordinate System
File (CSF).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} A CSF will be created when
exporting to the MFM format. The CSF will have the same name as the MFM.

### Inputs {#inputs .heading3}

Files in the Grid Analysis format can be imported using either the
**Import single file** or the **Import multiple files** options.

When importing a single file, both the **Source file** and the
**Coordinate System File Browse** must be specified before **Next** is
enabled. If the source file contains more than one geometry, you will be
presented with a dialog asking you to choose which geometry to use. The
geometry should match the geometry specified in the Coordinate System
File used to import the Grid layer.

![](o367834.png){#f367834 .hgdalloutputslinkedgeomediatemplate
height="280" width="485" vspace="0" hspace="0" align="bottom"
border="0"}

When importing multiple files, select the folder containing the data
files and enter GeoMedia Grid (*\*.mfm*) as the **Format**. When
**Next** is clicked, a dialog will open, requesting a Coordinate System
File. Enter the CSF and click **OK** to start the import process. Only
one CSF may be specified for the collection of MFM files. If the MFM
files have more than one geometry, then import the files as separate
collections based upon common CSF files.

No further user input is required to import (a) file(s) in the Grid
Analysis format.
