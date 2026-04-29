#### Exporting Layout Sheets and Templates {#t132153 .heading4}

**Export Layout** lets you export the active layout sheet in the layout
window to any one of the following external files:

- GeoMedia Layout Sheet (*.gls*)
- GeoMedia Layout Template (*.glt*), the default for first time use
- Bitmap image (*.bmp*)
- JPEG File Interchange Format image (*.jpg*)
- Tagged Image File Format image -- TIFF (*.tif*)
- Georeferenced TIFF - GeoTIFF (.*tif*)
- JPEG 2000 (\*.jp2)
- Portable Network Graphics (\*.png)
- TIFF with LZ77 Compression (\*.tif)
- GeoTIFF with LZ77 Compression (\*.tif)
- Binary TIFF with CCITT Group 4 Compression (\*.tif)
- Binary GeoTIFF with CCITT Group 4 Compression (\*.tif)

The GeoMedia Layout Sheet (*.gls*) is intended to be a fully composed
plot layout that can be stored as an external disk file outside of its
originating GeoWorkspace, containing layout graphics and map graphics.
The status of the map graphics in the sheet, static mode or dynamic
mode, is maintained during the export.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Before exporting a sheet, you can
use the **[Update Map
Graphics](updating_map_graphics.htm "Updating Map Graphics"){#h132154
.jumptemplate target="_self"}** command to update the graphics with any
changes in the map window, including the addition or removal of legend
entries as well as any style modifications.

The (*.gls*) file is limited to a single layout, supporting background
and working sheets. The exported file can be imported back into its
originating workspace where it can then be updated and plotted,
providing a useful mechanism for maintaining dynamic plot files outside
of the workspace.

To support importing *.gls* files, both interactively and in batch
plotting in GeoMedia Professional, the **Export Layout** command assigns
a set of custom attributes to the GeoMedia layout sheet file that define
particular characteristics of the sheet being exported.  These
attributes are used during the import to verify that the layout sheet is
being imported into its originating GeoWorkspace.  The attributes can be
reviewed by selecting a GeoMedia layout sheet in Windows Explorer,
clicking the right mouse button, and then selecting the properties of
the file.  The two custom attributes as follows:

1.  Name of the originating GeoWorkspace (**drive:\\folder\\name**).
     When shared network drives are referenced, the attribute value
    reflects the Universal Naming Convention (UNC).

    **Attribute:**

    **Name:**  GeoWorkspace

    **Type:**  Text

    **Value:** *C:\\GeoWorkspaces\\USSampleData.gws* (for example)

2.  Name of the layout sheet being exported.

    **Attribute:**

    **Name:**  SheetName

    **Type:**  Text

    **Value:**  Harrison County (for example)

When importing *.gls* files, all effort is made to reproduce the
originating map window for each map found in the exported *.gls* file.
 If the originating map window can not be found during the import, the
software will attempt to create a new map window, using a Named Legend
whose name exactly matches the originating map window name. To minimize
problems associated with deleted map windows, it is recommended that a
Named Legend exists that portrays all of the features found in the
originating map window for each map found in the exported layout sheet.
 

The GeoMedia Layout Template (*.glt*) is intended to store standard
title block type graphics and information used across an enterprise. The
(*.glt*) file is limited to a single layout, supporting background and
working sheets. During the export, any map graphics contained in the
sheet will be ignored, exporting only the layout graphics.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} A distinction is made between map
graphics and layout graphics. Map graphics are those graphics that
originated in the map window, and includes a map, legend, scale bar, or
north arrow. Layout graphics are those graphics that originated in the
layout window, including layout frames that were placed using the
**Insert Layout Frames** command, as well as text, borders, and other
graphic objects placed using any of the drawing or placement commands.

The Bitmap (*.bmp*), JPEG File Interchange Format (*.jpg*), Tagged Image
File Format (*.tif*), GeoTIFF (*.tif),* Portable Network Graphics
(.*png*), TIFF with LZ77 Compression (*.tif),* GeoTIFF with LZ77
Compression (*.tif)*, JPEG 2000 (*.jp2*), and Binary TIFF/GeoTIFF with
CCITT Group 4 Compression (.tif) files are image formats intended to
support fully composed layouts that can be stored as external disk
files, providing a useful mechanism for maintaining static plot files
outside of the workspace. These are standard industry file formats that
can be opened and manipulated in third party applications, such as word
processing or desktop publishing. File resolutions are supported between
72 and 4000 dpi for Binary TIFF/GeoTIFF with CCITT Group 4 Compression,
and between 72 and 800 dpi for other types.

For GeoTIFF, if the layout sheet has more than one map frame, you must
first manually select a *base map* to be used for georeferencing the
entire sheet. If the layout sheet has a single map frame, the GeoTIFF
tags are obtained from the available map frame. If you start the command
without selecting a map frame, in the case of multiple map frames, the
command terminates after informing you that you must select a map frame.

### Exporting .gls, .glt, .bmp, .jpg, .png, .jp2 or .tif files {#exporting-.gls-.glt-.bmp-.jpg-.png-.jp2-or-.tif-files .heading3}

1.  Verify that you have the appropriate information in the active
    layout sheet.
2.  *For GeoTIFF only:* Select the appropriate map frame to specify the
    appropriate coordinate system, if more than one map frame exists.
3.  Select **Layout \> Sheets and Layers \> Sheets \> Export Layout**.
4.  Browse for the appropriate folder in the **Save in** drop-down list
    on the **[Export Layout Sheet
    As](save_as_common_dialog_box.htm "Save As (Common) Dialog Box"){#h130906
    .jumptemplate target="_self"}** dialog box.
5.  For **.***gls* and *.glt* files, select the appropriate file type
    from the **Save as type** drop-down list, and type the name of the
    file to export in the **File name** field; then click **Save** to
    write the active layout sheet to the specified name.
6.  For *.bmp*, *.jpg*, *.jp2*, *.png*, and *.tif* files, select the
    appropriate file type from the **Save as type** drop-down list, and
    type the name of the file to export in the **File name** field; then
    click **Save**.
7.  On the **[Export
    Options](export_options_dialog_box.htm "Export Options Dialog Box"){#h132156
    .jumptemplate target="_self"}** dialog box, select the appropriate
    **File resolution**, then click **OK** to write the active layout
    sheet to the specified name.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Working with Layout Sheets and                                       |
| Templates](132140.htm){target="_self"}                                |
|                                                                       |
| [Defining the Layout Window Page                                      |
| Setup](defining_the_layout_window_page_.htm){target="_self"}          |
|                                                                       |
| [Insert New Sheet](insert_new_sheet.htm){target="_self"}              |
|                                                                       |
| [Delete Sheet Command](delete_sheet_command.htm){target="_self"}      |
|                                                                       |
| [Rename Sheet](rename_sheet00000752.htm){target="_self"}              |
|                                                                       |
| [Importing Layout Sheets and                                          |
| Templates](importing_layout_sheets_and_temp.htm){target="_self"}      |
|                                                                       |
| [Printing Layout Sheets](printing_layout_sheets.htm){target="_self"}  |
+-----------------------------------------------------------------------+
