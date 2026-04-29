##### Export Layer to GeoMedia Terrain ASCII Format {#t367158 .heading5}

On the **Grid** tab, in the **Layer** panel, click **Layer \> Export to
File.**

To export a Grid Analysis layer to GeoMedia Terrain ASCII (ASC) format,
the user must specify a name and location for the exported file, as well
as the vertical datum, the format type, and a number of other grid
parameters.

The following procedure details the steps involved in exporting a
GeoMedia layer in GeoMedia Terrain format:

1.  Ensure that the current active Study Area contains the layer to be
    exported. This can be done by selecting the **List** command. In
    this example, we have loaded a DEM model from the data delivered
    with GMG.

    ![](o367676.png){#f367676 .hgdalloutputslinkedgeomediatemplate
    height="594" width="950" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  On the **Grid** tab, in the **Layer** panel, click **Export to
    File**, which displays a list of all the layers available in the
    currently active Study Area.

    ![](o367677.png){#f367677 .hgdalloutputslinkedgeomediatemplate
    height="324" width="317" vspace="0" hspace="0" align="bottom"
    border="0"}You are

3.  Select the layer to be exported from the list; then click **OK** to
    display the Save As dialog box.

    ![](o367678.png){#f367678 .hgdalloutputslinkedgeomediatemplate
    height="337" width="551" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  Select the **GeoMedia Terrain ASCII** format from the Save as type
    drop-down list; then select a name and location for the ASCII file -
    DEM Export.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Ensure that the
    filename conforms to Windows naming conventions for filenames.

    ![](o367679.png){#f367679 .hgdalloutputslinkedgeomediatemplate
    height="180" width="454" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  Click **Save** to start the ASCII export process.

6.  The Export to GeoMedia Terrain ASCII grid dialog box should now
    appear with the filename and location you previously selected filled
    in. You will also notice that the Grid layer you chose to export is
    referenced, as are all its relevant parameters. You should also
    notice that **OK** is not active, meaning there is still some
    parameter that needs to be entered. That parameter is the **Vertical
    datum** that is required by the GM Terrain software to reference the
    Z values from.

    ![](o367680.png){#f367680 .hgdalloutputslinkedgeomediatemplate
    height="324" width="613" vspace="0" hspace="0" align="bottom"
    border="0"}

7.  Select one of the three **Vertical datum** options - **Mean Sea
    Level (MSL)**, **National Geodetic Vertical Datum 1929 (NGDV29)**,
    or **North American Vertical Datum 1988 (NAVD88)**. Refer to the
    GeoMedia Terrain documentation for information about supported
    vertical datums.

8.  At this point, **OK** should be enabled, and you can click it to
    export the selected Grid layer to the default ASCII format.

You should closely investigate the following export process options on
the Export to GeoMedia Terrain ASCII grid dialog box, as they will
affect the end result:

**Write .csf**-This check box is used to automatically create a
coordinate system file (.csf) with the same base name as the output
file, stored in the same folder. If checked, the process will create a
.csf file based on the coordinate system of the current Study Area.
Creating a .csf file is optional to allow you to avoid creating
duplicate .csf files in instances where multiple layers from the same
Study Area are being exported. In such cases, one .csf would be
sufficient to reference all the individual Terrain ASCII files. Note
that both GeoMedia Terrain and Grid Analysis require a .csf file in
order to import a Terrain ASCII format file.

**Format type**-The options are Z-only and XYZ, with XYZ being the
default setting. As mentioned earlier, the major difference between
these two file types is the increased size of the file when the XYZ
option is selected. As a general rule of thumb, when exporting large
terrain models, the Z-only option should be selected. Refer to the
GeoMedia Terrain documentation for more information.

**Grid Parameters**-This section lists a variety of information about
the selected Grid layer. If the Z-only format type is selected, an
encoding order can be specified; otherwise, it will be encoded in Upper
Left Vertical order.

**Void value**-This field is used to specify a numeric flag value for
the Grid zone value VOID.
