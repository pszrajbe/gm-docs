#### Import Files Overview {#t367237 .heading4}

The **Import** Wizard imports one or more
[raster](glossary.htm#o368998 "Raster"){#h369017 .jumptemplate
target="_self"}/grid formatted files. Imported files must have
georeferencing information available, either as coordinate system files,
or as an integral part of the file format (for instance, USGS DEM files
in SDTS format).

To open, click **Grid** tab \> **Study Area** \> **Import**.

When a single file is imported, the **Import** Wizard creates a new
Study Area for that file. When multiple files are imported, the
**Import** Wizard creates a new Study Area for each unique combination
of cell resolution and coordinate system information found in the
imported files.

![](o367811.png){#f367811 .hgdalloutputslinkedgeomediatemplate
height="393" width="553" vspace="0" hspace="0" align="bottom"
border="0"}

You can either accept the default name(s) given to the Study Area(s) or
assign a new name(s). When the cell resolution and coordinate system
information of one or more imported grid layers match those of existing
Study Area(s), you can place imported layer(s) in the existing Study
Area(s).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The location of the
[tie-point](tie_point_definitions.htm "Tie-point Definitions"){#h367812
.jumptemplate target="_self"} is an important factor to consider when
importing these grid files.

Different file formats require different types and amounts of input from
the user. The information presented on this page is applicable to all
file formats. For information about importing a specific grid file
format, refer to the page for that particular format.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}  Different values are often used
to represent VOID cells.  If after importing a file or collection of
files, you encounter a value that looks anomalous, this anomalous value
likely represents VOID.  To remove such values, you can either use the
**Recode** command to recode the values to VOID, or alternatively, use
the **View Legends** command to interactively change the values to VOID.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Non-square cells are not
supported.

Inputs

The **Import** **Wizard** can import grid data in the following formats.
 

![light_bulb_icon](light_bulb_icon.png){#f769381_3
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The formats designated below in
bold type require georeferencing information in the form of a coordinate
system file.

**[ArcGrid Binary (interchange)
(\*.flt)](importarcbinary-details.htm "Import an ArcGrid Binary (interchange) File"){#h367813
.jumptemplate target="_self"}**

**[ArcGrid ASCII (interchange)
(\*.asc)](importarcascii-details.htm "Import an ArcGrid ASCII (interchange) File"){#h367814
.jumptemplate target="_self"}**

**[ASCII tab-delimited text
(\*.txt)](importtxt-details.htm "Import a TXT Grid File"){#h367815
.jumptemplate target="_self"}**

[USGS DEM
(\*.dem](importdemformat-details.htm "Import a USGS DEM File"){#h367816
.jumptemplate target="_self"})

[DTED (\*.dt0, \*.dt1,
\*.dt2)](importdted-details.htm "Import a DTED File"){#h367817
.jumptemplate target="_self"}

**[Enhanced Compression Wavelet
(\*.ecw)](importecw-details.htm "Import an ECW File"){#h367818
.jumptemplate target="_self"}**

![light_bulb_icon](light_bulb_icon.png){#f769381_4
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} A coordinate system file is
required for this file type; however, the user-specified coordinate
system file is only used when the test for an internal coordinate system
fails.

**[Grid Analysis native format
(\*.mfm)](importmfm-details.htm "Import a Grid Analysis File"){#h367819
.jumptemplate target="_self"}**

[GeoTIFF
(\*.tif)](importgeotif-details.htm "Import a GeoTIFF File"){#h367820
.jumptemplate target="_self"}

**[GeoMedia Terrain ASCII
(\*.asc)](importgmt_ascii-details.htm "Import an GMT ASCII File"){#h367821
.jumptemplate target="_self"}**

**[Intergraph GRD
(\*.grd)](importgrd-details.htm "Import an Intergraph GRD File"){#h367822
.jumptemplate target="_self"}**

**[USGS NED Binary
(\*.bil)](importnedbinary-details.htm "Import a USGS NED Binary File"){#h367823
.jumptemplate target="_self"}**

[USGS SDTS
(\*.ddf)](importsdts-details.htm "Import a USGS SDTS File"){#h367824
.jumptemplate target="_self"}

[National Imagery Transmission Format (NITF)
(\*.ntf)](importnitf-details.htm "Import a NITF File"){#h367825
.jumptemplate target="_self"}

**[Raw Binary
(\*.bin)](importbin-details.htm "Import a Raw Binary (interchange) File"){#h367826
.jumptemplate target="_self"}**

[Multiresolution Seamless Image Database (MrSID)
(\*.sid)](importmrsid-details.htm "Import a MrSID File"){#h367827
.jumptemplate target="_self"}\*

![light_bulb_icon](light_bulb_icon.png){#f769381_5
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}There are two types of MrSid files.
One requires a coordinate system file, and one does not.

**[TIFF (\*.tif) with world file
(\*.tfw)](importtif-details.htm "Import a TIFF File with a World File"){#h367828
.jumptemplate target="_self"}**

[XYZ text (\*.xyz)](importxyz-details.htm "Import an XYZ File"){#h367829
.jumptemplate target="_self"}

\* MrSID files do not always carry projection information. In the
instances where the MrSID files do not carry the required projection
information, choose the *MrSID (\*.sid) with CSF File (\*.csf)*.

In addition, user-input information is required for ArcGrid Binary
(interchange) (\*.flt), ArcGrid ASCII (interchange) (\*.asc), ASCII
tab-delimited text (\*.txt), Raw Binary (\*.bin), and XYZ text (\*xyz)
files. For more information, see the pages for these specific file
formats.

Results

The **Import Wizard** results in one grid layer, in native GeoMedia
format, for each imported layer.

When all the imported files have the same coordinate system and cell
resolution, a single new Study Area is generated. When the imported
files have different coordinate systems and/or cell resolutions, a
unique Study Area is created for each coordinate system/cell resolution
combination. Any Study Area created by the **Import** Wizard is assigned
a default name, which can be either accepted or changed during the
import process.

The import process produces a report listing the
[attributes](glossary.htm#o368980 "Attribute"){#h371546 .jumptemplate
target="_self"} of each file and Study Area. You can copy this file, in
part or in entirety, and paste into a document for future use.

Importing Files

The **Import wizard** has three screens: Import File(s) screen,
**Select/Rename Destination Study Area(s)** screen, and **Import file(s)
report** screen.

Select Files to Import

Select either **Import single file** or **Import multiple files**.

- Use **Import single file** to import a single grid file. After
  selecting, browse to the file to be imported. The **Import Wizard**
  assesses the file, and if it is of a type that requires a coordinate
  system file, the **Coordinate System File** field and **Browse**
  button become active. Browse to and select the appropriate file.

  The **Next** button at the bottom of the screen becomes enabled only
  when georeferencing information has been provided, either as part of
  the grid file, or as a coordinate system file. For some file formats
  additional, user-supplied information is required: (ArcGrid Binary
  (interchange) (\*.flt), ArcGrid ASCII (interchange) (\*.asc), ASCII
  tab-delimited text (\*.txt), Raw Binary (\*.bin), and XYZ text
  (\*xyz)).

  For these formats, click **Next** to open a dialog to enter that
  information.

  For all other formats, click **Next** to go to the second **Import**
  **Wizard** screen.

- Use **Import multiple files** to import more than one file at a time.
  It is available only for files in USGS DEM (\*.dem), DTED (\*.dt0,
  \*.dt1, \*.dt2), ECW (\*.ecw), Grid Analysis native format (\*.mfm),
  GeoTIFF (\*.tif), Intergraph GRD (\*.grd), NITF (\*.ntf), USGS SDTS
  (\*catd.ddf), MrSID (\*.sid), or TIFF (\*.tif) with world file
  (\*.tfw) format.

  After selecting this option, browse to the folder containing the files
  to be imported. Click the **Format** list to specify the format. The
  **Import** **Wizard** identifies files of this format in the specified
  location, and displays them in the **Available** **files** list.

  ![light_bulb_icon](light_bulb_icon.png){#f769381_6
  .sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
  hspace="0" align="bottom" border="0"}Stop the search at any time by
  pressing the ESC key on the keyboard.

- To import files in more than one format, repeat the step of entering
  **Format** information. The **Available files** list is updated to add
  any files of that format found in the **Source folder**.

  Select files from the **Available files** list using standard
  techniques (click, click-and-drag, shift-click, and CTRL-click) and
  use the arrow buttons to construct a **Selected files** list,
  specifying the files to be imported. Once the **Selected files** list
  has been created, the **Next** button is enabled.

- When either Grid Analysis native format (\*.mfm) files or GeoMedia GRD
  (\*.grd) files without readable headers are imported, clicking
  **Next** displays a screen asking for a coordinate system file.
  **Browse** to the appropriate file, and click **OK**. Only one
  coordinate system file can be specified, so it is very important that
  all the files are referenced to the same coordinate system.

Specify the Destination Study Area

The **Select/Rename Destination Study Area(s)** screen displays, in tree
form, the Connection(s), Study Area(s), and imported file(s). There are
three functions available in this screen:

- Study Areas created by the **Import** **Wizard** are assigned default
  names, which can be either accepted or changed. To rename a Study
  Area, right-click on the Study Area name, and choose **Change Study
  Area Name**. In the New Study Area dialog, type the new name then
  click **OK**.

- When the Workspace contains one or more Study Areas that have the same
  cell resolution and coordinate system parameters as the imported
  file(s), imported grid layers can be, optionally, reassigned to an
  existing Study Area. To move all imported grid layers from the default
  Study Area to an existing one, right-click on the name of the Study
  Area created by the Import Wizard, select the **Save to Existing Study
  Area** option, and specify a destination Study Area.

  To move one imported grid layer to an existing Study Area, right-click
  on the grid layer name, select the **Save to Existing Study Area**
  option, and select the new destination Study Area.

  In both cases, the imported grid layer(s) appear under the new
  destination Study Area in the tree view.

- You can rename imported grid layers. To rename, right-click on the
  grid layer name and choose **Change Layer Name**. Enter the new name
  in the **Change Layer Name** dialog, and click **OK**.

Import Files Report

Click **Next** to open the **Import file(s) report** screen to see
information about the imported layer(s). You can select the text, in
part or in whole, and copy and paste into a document for future use.

Complete Import Process

Click **Finished** to finish the import process, and close the
**Import** **Wizard**.
