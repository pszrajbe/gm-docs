#### Inserting Cartographic Grids {#t132315 .heading4}

**Insert Cartographic Grid** lets you create and insert cartographic
grids for plotting presentation that can be comprised of any combination
of a neatline, grid lines, ticks and crosses, their corresponding
labels, and a border in the layout window.  All cartographic grid
components are placed as a group so they can be selected with a single
click on any one of the components.  With **Insert Cartographic Grid**,
you can also specify unit settings for Geographic, Projection, and paper
parameters, but the command does not support map graphics from
Geocentric coordinate systems.  To use this command, you must first have
placed a map in the active layout sheet with the **[Insert
Map](inserting_maps_into_layout_sheets.htm "Inserting Maps into Layout Sheets"){#h132180
.jumptemplate target="_self"}** or **[Insert Graphics into Layout
Frames](inserting_graphics_into_layout_frames.htm "Inserting Graphics into Layout Frames"){#h132185
.jumptemplate target="_self"}** commands.  

After placing the map, you use the tabs on the **[Insert Cartographic
Grid](cartographic_grid_dialog_box.htm "Cartographic Grid Dialog box"){#h132316
.jumptemplate target="_self"}** dialog box to define the grid
components.  In addition, this command lets you save the current
settings to a Cartographic Grid Definition file (*.xml*) where they are
persisted as a user preference and available for subsequent cartographic
grid workflows as well as batch plotting composition in GeoMedia
Professional.  You can load saved settings from a Cartographic Grid
Definition file, except for the neatline extent type and the neatline
extent, which are obtained from the selected map.  When saving a grid
definition file, you will be prompted to save the coordinate system file
if you have changed any of the coordinate systems.  If you cancel out of
the coordinate system file **Save** dialog box, the grid definition file
will be invalidated, meaning that when you attempt to reuse the grid
definition file, there will be no reference to the changed coordinate
system.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The grid placed by this command is
static; it is not updated automatically in the layout window when view
rotations or coordinates transformation occur in the map window.  In
such cases, the grid must be regenerated.

To Define Cartographic Grids

1.  Insert a map into the layout sheet.

2.  Select **Layout** **\> Composition \> Grids and Index \> Insert
    Cartographic Grid** to open the **[Insert Cartographic
    Grid](cartographic_grid_dialog_box.htm "Cartographic Grid Dialog box"){#h132316_2
    .jumptemplate target="_self"}** dialog box**.**

3.  Define the appropriate parameters on the appropriate tabs.

4.  Click **Preview** to display the grid; then click **OK** or
    **Cancel**.

    OR

    Click **OK** to accept the grid and to dismiss the dialog box.

    OR

    Click **Cancel** to remove the grid and to dismiss the dialog box.

###  {#section .heading3}

To Define a Neatline

1.  Select the
    **[Neatline](neatline_tab_(cartographic_grid).htm "Neatline Tab (Cartographic Grid)"){#h132318
    .jumptemplate target="_self"}** tab on the **[Insert Cartographic
    Grid](cartographic_grid_dialog_box.htm "Cartographic Grid Dialog box"){#h132316_3
    .jumptemplate target="_self"}** dialog box.

2.  *Optional:*  Click **Neatline Coordinate System** to define the
    neatline extent in a coordinate space other than the current
    GeoWorkspace coordinate system setting.

3.  Select the neatline type as **Geographic** or **Projection** to
    define the extent of the neatline.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} You can save the
    cartographic grid definition to an *.xml* file.  By design, the
    saved information in the *.xml* does not include the projected
    versus geographic setting of the neat line.

4.  *Optional:*  Type changes in the **Upper left corner** and **Lower
    right corner** fields.

    OR

    Click **Define Extent**; then place two data points to define the
    neatline extent.

5.  *Optional:*  Check the **Place neatline** check box; then specify
    the neatline **Style** settings.

6.  *Optional:*  Check the **Place corner labels** check box; then
    select the **Type** option.

7.  *Optional:* Select **Orientation** from the drop-down list.

8.  *Optional:*  Click **Font** to change the font values.

9.  *Optional:*  Click **Advanced** to set the advanced label formatting
    options.

###  {#section-1 .heading3}

To Define a Grid

1.  Select the
    **[Grid](grid_tab_cartographic_grid.htm "Grid Tab (Cartographic Grid)"){#h132322
    .jumptemplate target="_self"}** tab on the **Insert Cartographic
    Grid** dialog box.
2.  **Optional:**  Click **Grid Coordinate System** to define the grid
    in a coordinate space other than the current GeoWorkspace coordinate
    system setting.
3.  Select the grid type as **Geographic** or **Projection** for
    defining the grid intervals.
4.  *Optional:*  Type changes in the **Grid intervals** fields.
5.  *Optional:*  Type changes in the **Skip intervals** fields.
6.  *Optional:*  Check the **Define intervals in paper units** check
    box; then specify the **Grid intervals** and **Skip intervals** in
    paper units.
7.  *Optional:*  Check the **Place grid** check box; then specify the
    grid **Style** settings.
8.  *Optional:*  Check the **Place edge labels** check box; then specify
    the **Orientation** from the drop-down list.
9.  *Optional:*  Click **Font** to change the font values.
10. *Optional:*  Click **Advanced** to set the advanced label formatting
    options.

###  {#section-2 .heading3}

To Define Ticks and Crosses

1.  Select the **[Ticks and
    Crosses](ticks_and_crosses_tab.htm "Ticks and Crosses Tab (Cartographic Grid)"){#h132324
    .jumptemplate target="_self"}** tab on the **Insert Cartographic
    Grid** dialog box.
2.  *Optional:* Click **Ticks and Crosses Coordinate System** to define
    the ticks and crosses in a coordinate space other than the current
    GeoWorkspace coordinate system setting.
3.  Select the ticks and crosses type as **Geographic** or
    **Projection** to define the ticks and crosses intervals.
4.  *Optional:*  Type changes in the **Tick and cross intervals**
    fields.
5.  *Optional:*  Type changes in the **Skip intervals** fields.
6.  *Optional:*  Check the **Define intervals in paper units** check
    box; then specify the **Tick and Cross intervals** and **Skip
    intervals** in paper units.
7.  *Optional:*  Check the **Place ticks** check box; then specify the
    grid **Style**, **Length**, and **Position** settings.
8.  *Optional:*  Check the **Place crosses** check box; then specify the
    grid **Style** and **Length** settings.
9.  *Optional:*  Check the **Place edge label** check box; then specify
    the **Orientation** from the drop-down list.
10. *Optional:*  Click **Font** to change the font values.
11. *Optional:*  Click **Advanced** to set the advanced label formatting
    options.

###  {#section-3 .heading3}

To Place a Border

1.  Select the
    **[Border](border_tab_(cartographic_grid).htm "Border Tab (Cartographic Grid)"){#h132326
    .jumptemplate target="_self"}** tab on the **Insert Cartographic
    Grid** dialog box.
2.  Check the **Place border around neatline** check box.
3.  Type the appropriate values settings for the **Top margin**,
    **Bottom margin**, **Left margin**, and **Right margin** fields.
4.  Specify the **Style** settings.

###  {#section-4 .heading3}

To Modify Cartographic Grids

1.  Place a cartographic grid.
2.  Select the cartographic grid and ungroup the components using the
    **Ungroup** command.
3.  Remove or adjust the position of the labels as necessary.
4.  Select the grid line(s) to edit with the **Select** tool.  On the
    right-click menu, select **Drop Line String**.  Using the **Select**
    tool, draw a fence around the grid line segments to remove, and
    press the **Delete** key.  Clean up grid lines as necessary using
    the **[Extend to
    Intersection](extending_elements_to_intersection_in_the_layout_window.htm "Extending Elements to Intersection in the Layout Window"){#h132329
    .jumptemplate target="_self"}** command.

###  {#section-5 .heading3}

To Load a Cartographic Grid Definition File

1.  Insert a map into the layout sheet.

Select the map frame, and then select Layout \> Composition \> Grids and
Index \> Insert Cartographic Grid.

1.  Click **Load**.
2.  Select the appropriate file; then click **OK** to load the setting
    to the **Insert Cartographic Grid** dialog box.
3.  Define the appropriate neatline extent style and neatline extent.
4.  Continue with your **Cartographic Grid** workflow.

###  {#section-6 .heading3}

To Save a Cartographic Grid Definition XML File

1.  Define the appropriate parameters on the **[Insert Cartographic
    Grid](cartographic_grid_dialog_box.htm "Cartographic Grid Dialog box"){#h132316_4
    .jumptemplate target="_self"}** dialog box.
2.  Click **Save**.
3.  Select the appropriate filename and its location; then click **OK**
    to save the settings and return to the **Insert Cartographic Grid**
    dialog box.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can save the cartographic grid
definition to an *.xml* file.  By design, the saved information in the
*.xml* does not include the projected versus geographic setting of the
neat line.

+---------------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                                    |
|                                                                                             |
| [Additional Layout Window Tools](132295.htm){target="_self"}                                |
|                                                                                             |
| [Displaying and Modifying Layout Graphic Element                                            |
| Properties](displaying_and_modifying_layout_graphic_element_properties.htm){target="_self"} |
|                                                                                             |
| [Measure Distance in Layout](measure_distance_in_layout.htm){target="_self"}                |
|                                                                                             |
| [Changing SmartSnap Settings](changing_smartsnap_settings.htm){target="_self"}              |
|                                                                                             |
| [Inserting a Data Table in Layout](inserting_a_data_table_in_layout.htm){target="_self"}    |
+---------------------------------------------------------------------------------------------+
