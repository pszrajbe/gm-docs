#### Create Elevation Footprints {#t447383 .heading4}

Use **Create Elevation Footprints** command to create elevation
footprints for a collection of elevation files. The created footprint
features are placed into a new GeoMedia Area feature class and are
designed for use as input into the **[Elevation
Workbench](lidarworkbench-details.htm "Elevation Workbench"){#h448747
.jumptemplate target="_self"}** command.

To open, click **Grid** tab \> **Utilities** \> **Grid \>** **Create
Elevation Footprints**.

Using the command, you can select elevation files using the following
methods:

- Browse to a location on disk and select the elevation files for which
  you want to create elevation footprints.
- Use the built-in search capability.
- Drag and drop elevation files from Windows Explorer into the command.

You can create footprints for one or more elevation files of the same
projection. Once you have selected the files for which you want to
create footprints, specify a target connection and a feature class name.
Once all of the parameters have been chosen, the command creates
footprints from the information within the selected elevation files and
inserts them into the specified feature class.

To use this command, one or more read-write connections must exist for
the active GeoWorkspace.

Supported Formats

The elevation file formats supported by the **Create Elevation
Footprints** command are:

- DTED (\*.dt?)

- Enhanced Compressed Wavelet (\*.ecw)

- ERDAS IMAGINE (\*.img)

- Intergraph GRD (\*.grd) \* †

- Grid Analysis native format (\*.mfm) \*

- GeoTiff (\*.tif)

- LiDAR LAS Files (\*.las) \*

- LiDAR LAZ Files (\*.laz) \*

- MrSID (\*.sid)

- NITF (\*.ntf)

- USGS DEM (\*.dem)

- USGS SDTS (\*.catd)

  **\*** Denotes file formats that require an external Coordinate System
  File (CSF).

  † If the footprint information is stored within the accompanying
  design file, use the [Import
  Files](importfile-details.htm "Import Files Overview"){#h660593
  .jumptemplate target="_self"} command to process these files because
  this combination of files cannot be processed using the **Create
  Elevation Footprints** command.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can use the **All Files
(\*.\*)** option for elevation files that are not specifically noted
above. When **All Files (\*.\*)** option is used, the system attempts to
open the file using the Geospatial Data Abstraction Library (GDAL). If
footprints are generated using this option, then Grid Analysis is able
to process these files. If no footprints are generated, then all
attempts to locate a suitable translator will fail, and Grid Analysis
will not be able to process these files.

Inputs

The **Create Elevation Footprints** command accepts only elevation files
of the formats shown above.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} All of the input elevation files
must conform to a uniform set of projection parameters. To process a
collection of elevation files with different projections, you must use
the command multiple times.

Outputs

The **Create Elevation Footprints** command outputs the following
footprint features to a user-specified feature class:

- X and Y coordinates (output as a Polygon Geometry representing the
  MBR); this information is read directly from the elevation file header
  and is not calculated by reading all of the points in the source file.
- Source file name and path.

Output Feature Class Schema

  ---------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ----------------- --------------
  Name       Description                                                                                                                                                                     Type              Size (Bytes)
  ID         *ID* attribute is the primary key.                                                                                                                                              AutoNumber        4
  Geometry   *Geometry* attribute contains a Polygon Feature. This attribute is not visible from the GeoMedia data window.                                                                   PolygonGeometry   120
  FileName   *FileName* attribute contains the name and path of the source file. The size of the *FileName* attribute is determined by the maximum length of all the full input file names   Varchar           variable
  ---------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ----------------- --------------

User Feedback

Feedback regarding the feature creation process is provided on the
**Create Elevation Footprints Log Summary** dialog, which displays
errors, warnings, and informational messages after all input files have
been evaluated and/or processed.

Click **Copy to Clipboard** on the **Create Elevation Footprints Log
Summary** dialog if you want to copy/paste the contents of the log, or
click **Close** to dismiss the dialog.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}If the log only contains
information entries, you are exited from the command. However, if this
log contains errors or warnings, you are returned to the **Create
Elevation Footprints** dialog.
