#### Importing Layout Sheets and Templates {#t132152 .heading4}

**Import Layout** lets you import the following external layout sheets
and templates into the workspace:

- GeoMedia Layout Sheets (*.gls*)
- GeoMedia Layout Templates (*.glt*), the default for first time use
- SmartSketch Template Files (*.igt*)
- SmartSketch Files (*.igr*)
- Microstation Layout Templates (*.dgn*)

The GeoMedia Layout Sheet (*.gls*) is intended to be a fully composed
plot layout that can be stored as an external disk file outside of its
originating GeoWorkspace, containing layout graphics and map graphics.
The status of the map graphics in the sheet, static mode or dynamic
mode, is maintained. The (*.gls*) file is limited to a single layout,
supporting background and working sheets. It should be imported into the
originating workspace, where it can then be updated, plotted, and
exported, providing a useful mechanism for maintaining dynamic plot
files outside of the workspace.

To support importing *.gls* files, both interactively and in batch
plotting in GeoMedia Professional, the **Export Layout** command assigns
a custom attribute to the GeoMedia layout sheet file that defines
particular characteristics of the sheet being exported.  You can access
this attribute by selecting a GeoMedia layout sheet in Windows Explorer,
clicking the right mouse button, and then selecting the properties of
the file.  The two custom attributes are as follows:

1.  **Name of the originating GeoWorkspace** (*drive:\\folder\\name*).
     When shared network drives are referenced, the attribute value
    reflects the Universal Naming Convention (UNC).

    **Attribute:**

    **Name:**  GeoWorkspace

    **Type:**  Text

    **Value:** *C:\\GeoWorkspaces\\USSampleData.gws* (for example)

2.  Name of the layout sheet being exported.

When importing *.gls* files, all effort is made to reproduce the
originating map window for each map found in the exported *.gls* file.
 If the originating map window can not be found during the import, the
software will attempt to create a new map window, using a Named Legend
whose name exactly matches the originating map window name. To minimize
problems associated with deleted map windows, it is recommended that a
Named Legend exists that portrays all of the features found in the
originating map window for each map found in the exported layout sheet.
 

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Problems may arise when trying to
import pre-GeoMedia 5.2 **.***gls* files, or if named legends no longer
exist.  In such cases, error messages are displayed to provide the
needed information.

The GeoMedia Layout Template (**.***glt*) is intended to store standard
title block type graphics and information used across an enterprise. The
(*.glt*) file is limited to a single layout, supporting background and
working sheets. It only contains layout graphics, including layout
frames that were placed using the **Insert Layout Frames** command, and
can be imported into any workspace.

The SmartSketch Template Files (*.igt*) and the SmartSketch Files
(*.igr*) are files or templates created in plotting workflows prior to
GeoMedia/GeoMedia Professional 4.0 and may contain a combination of map
graphics and layout graphics. When importing these file types, only the
layout graphics are imported. Map graphics are ignored, but the layout
frames used to contain the map graphics are imported to provide a point
of reference in the layout design. Since the older style layout frames
are not associated as a \"group\", they will need to be redrawn using
the **Insert Layout Frames** command. These file types may contain
multi-sheets, all of which will be imported.\
 \
The Microstation Layout Templates (*.dgn*) typically contain layout
graphics, such as borders and title block information. When importing
these types of graphics, it is important to note the difference between
the Microstation storage space and the layout sheet storage space.
Microstation graphics are typically stored in ground units and scaled at
plot time, whereas layout sheets are stored in paper units, and do not
require scaling at plot time. During the import, the Microstation
graphics will be scaled to fit on the paper layout. To ensure proper
scaling of the imported data, it is recommended that graphics be drawn
in the Microstation design file that define the limit of the graphics
being imported. For example, an A Size Sheet measures 8.5 x 11 inches.
If the intended output scale is 1:50,000, a rectangle should be drawn in
the design file that measures 425,000 (8.5 x 50,000) x 550,000 (11 x
50,000) inches. All data outside of the rectangle should be removed.
When the design file is imported, it will scale perfectly to an 8.5 x 11
inch sheet, appearing the same as if it were plotted at 1:50,000 out of
the design file.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- If importing a design file with the **Import Layout** command, only
  Version 7 or older design files are supported.  You will receive an
  error message if you attempt to import a Version 8 design file.
- Some SmartSketch components are not supported within the GeoMedia
  environment. The *.igt* and *.igr* files containing components such as
  Connectors and Smartlabel controls should not be used when importing
  into GeoMedia.
- A distinction is made between map graphics and layout graphics. Map
  graphics are those graphics that originated in a map window, and
  includes a map, legend, scale bar, or north arrow. Layout graphics are
  those graphics that originated in the layout window, in SmartSketch,
  or in MicroStation and includes layout frames, borders, titles, logos,
  and so forth.

 Importing .gls or .glt  files

1.  Select **Home \> Window \> Add / Show Windows \> Show Window \> Show
    Layout Window**.

2.  Select **Layout \> Sheets and Layers \> Sheets \> Import Layout**.

3.  Browse for the appropriate folder in the **Look in** drop-down list
    on the **Import Layout** dialog box.

4.  Select **GeoMedia Layout Sheets (\*.gls)** from the **Files of
    type** drop-down list; then select the appropriate *.gls* layout
    sheet file.

    OR

    Select **GeoMedia Layout Templates (\*.glt)** from the **Files of
    type** drop-down list; then select the appropriate *.glt* template
    file.

5.  Press **OK**.

    The selected sheet or template is appended (copied) into the current
    workspace as a new layout sheet, and it is made active.

###  {#section .heading3}

Importing .igt, or .igr files

1.  Select **Home \> Window \> Add / Show Windows \> Show Window \> Show
    Layout Window**.

2.  Select **Layout \> Sheets and Layers \> Sheets \> Import Layout**.

3.  Browse for the appropriate folder in the **Look in** drop-down list
    on the **Import Layout** dialog box.

4.  Select **SmartSketch Template Files (\*.igt)** from the **Files of
    type** drop-down list; then select the appropriate *.igt* template
    file.

    OR

    Select **SmartSketch Files (\*.igr)** from the **Files of type**
    drop-down list; then select the appropriate *.igr* drawing file.

5.  Press **OK**.

    The selected sheet(s) or template(s) are appended (copied) into the
    current workspace as new layout sheets, with the last sheet added
    made active.

###  {#section-1 .heading3}

Importing .dgn files

1.  Select **Home \> Window \> Add / Show Windows \> Show Window \> Show
    Layout Window**.

2.  Select **Layout \> Sheets and Layers \> Sheets \> Import Layout**.

3.  Browse for the appropriate folder in the **Look in** drop-down list
    on the **Import Layout** dialog box.

4.  Select **Microstation Layout Template (\*.dgn)** from the **Files of
    type** drop-down list; then select the appropriate *.dgn* layout
    template.

5.  Press **OK**.

    The selected layout template is appended (copied) into the current
    workspace as a new layout sheet, with the last sheet added made
    active.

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
| [Exporting Layout Sheets and                                          |
| Templates](exporting_a_layout_template.htm){target="_self"}           |
|                                                                       |
| [Printing Layout Sheets](printing_layout_sheets.htm){target="_self"}  |
+-----------------------------------------------------------------------+
