#### Creating a Thematic Display {#t130969 .heading4}

Thematic mapping is the process of classifying data based on attribute
values of the selected feature class.  All geometry types except image
can be mapped thematically and will update when the source data changes.
 You create thematic mappings with the **Add Thematic Legend Entries**
command.  With this command you select a feature or query to create a
legend entry, select a legend entry type, then define the appropriate
parameters to add a thematic legend entry to the legend of the active
map window.

You can create thematic legend entries for features of the following
types:  point, linear, area, and compound.  Image, graphic text, and
nongraphic types are not supported as thematic legend entries.

The parameters on the **[Add Thematic Legend
Entry](add_thematic_entry_dialog_box.htm "Add Thematic Legend Entry Dialog Box"){#h130966
.jumptemplate target="_self"}** dialog box vary depending on the type of
thematic display you have chosen to create.  For more information, see
the **[Select Style Dialog
Box](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"}**, **[Unique Value Thematic
Options](unique_values_dialog_box.htm "Unique Value Thematic Options"){#h130962
.jumptemplate target="_self"}**, **[Range Thematic
Options](range_thematic_options.htm "Range Thematic Options"){#h131085
.jumptemplate target="_self"},** **[Bar Chart
Options](608350.htm "Bar Chart Options"){#h609849 .jumptemplate
target="_self"},** and **[Pie Chart
Options](608351.htm "Pie Chart Options"){#h609850 .jumptemplate
target="_self"}** topics.

To Add a Standard Entry to the Legend

1.  Select **Home \> Legend \> Legends \> Add to Legend \> Add Thematic
    Legend Entry** to open the **[Add Thematic Legend
    Entry](add_thematic_entry_dialog_box.htm "Add Thematic Legend Entry Dialog Box"){#h130966_2
    .jumptemplate target="_self"}** dialog box.

2.  Select the feature class or query you want from the connections,
    queries, categories and reference features in the **Input feature**
    drop-down list.

3.  Select the **Standard** legend entry **Type**.

4.  Select the appropriate **Named style** from the **Styles** list.

5.  *Optional:*  Redefine the common properties of the **Style**.

6.  *Optional:*  Click **Name Style** to open the **[Name
    Style](name_style_dialog_box.htm "Name Style Dialog Box"){#h130972
    .jumptemplate target="_self"}** dialog box and to save the style as
    a named style.

7.  *Optional:*  Click **Properties** to open the **[Style
    Properties](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998
    .jumptemplate target="_self"}** dialog box and to redefine the
    style.

8.  Click **OK** on the **Add Thematic Legend Entry** dialog box to add
    the selected legend entries.

     An entry is created and added to the top of the legend, and the
    active map window reflects the changes.

###  {#section .heading3}

To Add Range Thematic Entries to the Legend

1.  Select **Home \> Legend \> Legends \> Add to Legend \> Add Thematic
    Legend Entry**.

2.  Select the feature class or query you want from the connections,
    queries, categories and reference features in the **Input features**
    drop-down list.

3.  Select the **Range Thematic** legend entry **Type**.

4.  From the **Thematic classes** frame, select the appropriate
    **Attribute for classification** from the drop-down list.

5.  *Optional:* Check the **Retain existing styles** check box to retain
    the existing styles for the matching thematic classes when
    **Classify** is clicked.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The check box is
    enabled only when the grid is populated. By default it is unchecked.

6.  Click **Classify**.

7.  Select the appropriate **Classification technique** from the
    drop-down list.

    If you select **Equal Range**, type the appropriate values in the
    **Begin value** and/or **End value** fields.

8.  Select the **Number of ranges** from the drop-down list.

9.  Click **Statistics** to review information for the selected
    attribute; then click **Close**.

10. Click **OK** on the **Classify** dialog box to populate the grids.

11. In the **Thematic styles** frame, click **Base style** to edit the
    style on the **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_2
    .jumptemplate target="_self"}** dialog box.

12. Check or uncheck the **Assign colors** check box; then if checked,
    select the color scheme from the drop-down list.

13. For a point style, a text style, a compound style that has a point
    style in it, or a linear style, check or uncheck the **Assign
    sizes/widths** check box; then, if checked, set the minimum/maximum
    size/width values.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} You can also
    perform the **Assign colors** and **Assign sizes/widths** operations
    before clicking **Classify**.

14. Edit the grid parameters as appropriate.

15. Check or uncheck the **Show count as percent** check box.

16. Click **OK** to add the selected thematic legend entries.

    An entry is created and added to the top of the legend for each
    thematic display, and the active map window reflects the changes.

###  {#section-1 .heading3}

To Add Unique Value Entries to the Legend

1.  Select **Home \> Legend \> Legends \> Add to Legend \> Add Thematic
    Legend Entry**.

2.  Select the feature class or query you want from the connections,
    queries, categories and reference features in the **Input features**
    drop-down list.

3.  Select the **Unique Value Thematic** legend entry **Type**.

4.  From the **Thematic classes** frame, select the appropriate
    **Attribute for classification** from the drop-down list.

5.  *Optional:* Check the **Retain existing styles** check box to retain
    the existing styles for the matching thematic classes when
    **Classify** is clicked.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}The check box is
    enabled only when the grid is populated. By default it is unchecked.

6.  Click **Classify** to populate the grids.

7.  In the **Thematic styles** frame, click **Base style** to edit the
    style on the **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970_3
    .jumptemplate target="_self"}** dialog box.

8.  Check or uncheck the **Assign colors** check box; then if checked,
    select the color scheme from the drop-down list.

9.  For a point style, a text style, a compound style that has a point
    style in it, or a linear style, check or uncheck the **Assign
    sizes/widths** check box; then, if checked, set the minimum/maximum
    size/width values.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_3
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} You can also
    perform the **Assign colors** and **Assign sizes/widths** operations
    before clicking **Classify**.

10. Edit the grid parameters as appropriate.

11. Check or uncheck the **Show count as percent** check box.

12. Click **OK** to add the selected thematic legend entries.

    An entry is created and added to the top of the legend for each
    thematic display, and the active map window reflects the changes.

To Add a Bar Chart Entry to the Legend

1.  Select **Home \> Legend \> Legends \> Add to Legend \> Add Thematic
    Legend Entry** to open the **[Add Thematic Legend
    Entry](add_thematic_entry_dialog_box.htm "Add Thematic Legend Entry Dialog Box"){#h130966_3
    .jumptemplate target="_self"}** dialog box.

2.  Select the feature class or query you want from the connections,
    queries, categories, and reference features in the **Input feature**
    drop-down list.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_4
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}You can create a bar
    chart legend entry for only Point and Areal types.

3.  Select the **Bar Chart** legend entry **Type**.

    A default Bar style is created.

    This style must be refined to provide, at a minimum, the attributes
    that participate in the bar style definition.

    The interface for creating **Bar Chart** legend entry is different
    for Point and Areal types.

    For Point type, this dialog box has the interface to define the bar
    chart properties.

    For Areal type, click **Style** to bring up the **Select Style**
    dialog box to define the bar chart properties.

4.  *Optional:*  Select the appropriate **Named style** from the
    **Styles** list.

5.  *Optional:*  Select a color scheme by selecting an item in the
    **Assign colors** drop-down list.

6.  Select the attributes that define the bar chart by checking the
    check boxes for the attributes.

7.  *Optional:* Change the colors for the attributes by double clicking
    the color cell for the selected attributes.

8.  *Optional:* Change the labels for the attributes in the Label cells
    for the selected attributes.

9.  *Optional:* Specify a **maximum bar length**. The attribute that has
    the maximum value will use this length. Other attributes will be
    rendered relative to this maximum length.

10. *Optional:* Check the **Display boundary** check box, and then
    specify a color if you want the line that bounds and separates each
    bar displayed.

11. *Optional:* Check or uncheck the **Stacked** check box to toggle
    between stacked and column charts.

12. *Optional:* Select the **Orientation** option to specify bar or
    column chart.

13. *Optional:*  Click **Name Style** to open the **[Name
    Style](name_style_dialog_box.htm "Name Style Dialog Box"){#h130972_2
    .jumptemplate target="_self"}** dialog box and to save the style as
    a named style.

14. *Optional:*  Click **Properties** to open the **[Style
    Properties](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998_2
    .jumptemplate target="_self"}** dialog box and to refine the style.

15. Click **OK** on the **Add Thematic Legend Entry** dialog box to add
    the selected legend entry.

    An entry is created and added to the top of the legend, and the
    active map window reflects the changes. For each attribute that
    defines the bar chart, a graphical user interface-only legend entry
    is also created with a color matching the selected color for the
    attribute.

    On hovering over the bar charts on the map window, a tooltip is
    displayed that shows the values of the attributes that compose the
    bar style definition. You can edit the tooltip by using the **Map
    Window Tooltip** command that is available on right click menu on
    the legend entry.

![light_bulb_icon](light_bulb_icon.png){#f769381_5
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} For Areal types, the bar chart
will be placed at the center point of the area features. The
**CENTERPOINT** expression for the **Geometry** property is the default.
This can be changed to a different expression on the **Advanced** tab of
the **Style Properties** dialog.

To Add a Pie Chart Entry to the Legend

1.  Select **Home \> Legend \> Legends \> Add to Legend \> Add Thematic
    Legend Entry** to open the **[Add Thematic Legend
    Entry](add_thematic_entry_dialog_box.htm "Add Thematic Legend Entry Dialog Box"){#h130966_4
    .jumptemplate target="_self"}** dialog box.

2.  Select the feature class or query you want from the connections,
    queries, categories, and reference features in the **Input feature**
    drop-down list.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_6
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} You can create a
    pie chart legend entry for only Point and Areal types.

3.  Select the **Pie Chart** legend entry **Type**.

    A default Pie style is created.

    This style must be refined to provide, at a minimum, the attributes
    that participate in the pie style definition.

    The interface for creating **Pie Chart** legend entry is different
    for Point and Areal types.

    For Point type, this dialog box has the interface to define the pie
    chart properties.

    For Areal type, click **Style** to bring up the **Select Style**
    dialog box to define the pie chart properties.

4.  *Optional:*  Select the appropriate **Named style** from the
    **Styles** list.

5.  *Optional:*  Select a color scheme by selecting an item in the
    **Assign colors** drop-down list.

6.  Select the attributes that define the pie chart by checking the
    check boxes for the attributes.

7.  *Optional:* Change the colors for the attributes by double clicking
    the color cells for the selected attributes.

8.  *Optional:* Change the labels for the attributes in the Label cells
    for the selected attributes.

9.  *Optional:* Specify a **Size** for the pie chart.

10. *Optional:* Check the **Display boundary** check box, and then
    specify a color if you want the line that bounds and separates each
    slice of the pie chart.

11. *Optional:*  Click **Name Style** to open the **[Name
    Style](name_style_dialog_box.htm "Name Style Dialog Box"){#h130972_3
    .jumptemplate target="_self"}** dialog box and to save the style as
    a named style.

12. *Optional:*  Click **Properties** to open the **[Style
    Properties](style_properties_dialog_box.htm "Style Properties Dialog Box"){#h130998_3
    .jumptemplate target="_self"}** dialog box and to redefine the
    style.

13. Click **OK** on the **Add Thematic Legend Entry** dialog box to add
    the selected legend entry.

    An entry is created and added to the top of the legend, and the
    active map window reflects the changes. For each attribute that
    defines the pie chart, a graphical user interface-only legend entry
    is also created with a color matching the selected color for the
    attribute.

    On hovering over the pie charts on the map window, a tooltip is
    displayed that shows the values of the attributes that compose the
    pie style definition. You can edit the tooltip by using the **Map
    Window Tooltip** command that is available on right click menu on
    the legend entry.

![light_bulb_icon](light_bulb_icon.png){#f769381_7
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} For Areal types, the pie chart
will be placed at the center point of the area features. The
**CENTERPOINT** expression for the **Geometry** property is the default.
This can be changed to a different expression on the **Advanced** tab of
the **Style Properties** dialog box.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Thematic Displays](131909.htm){target="_self"}                       |
|                                                                       |
| [Editing a Thematic                                                   |
| Display](editing_a_thematic_display.htm){target="_self"}              |
+-----------------------------------------------------------------------+
