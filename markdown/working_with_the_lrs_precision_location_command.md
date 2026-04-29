#### Working with the LRS Precision Location Command {#t131769 .heading4}

The **LRS Precision Location** command allows you to determine the LRS
(Linear Referencing System) position corresponding to a point on the map
or, alternately, to locate a point on the map according to the LRS
position you type.  

For LRS readout, as you move along or click on the LRS feature on the
map window, the corresponding LRS position consisting of LRS key fields,
measure value, and marker name/marker offset (if applicable) will be
displayed in the **LRS Precision Location** dockable control. Similarly,
for LRS key-ins, when you key in the LRS information consisting of LRS
key fields, measure value, or marker name/offset in the **LRS Keyin**
dialog box, the corresponding location is highlighted in the map window
and is supplied to any active GeoMedia command.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} *Measurement Reference Space* is a
Coordinate System setting that is copied from the GeoWorkspace to the
underlying objects behind the scene by the respective command. It allows
you to specify a measurement reference space to calculate the geometry
measures. The command honors the reference space setting specified on
the **Units and Formats** tab of the **GeoWorkspace Coordinate System**
dialog box.

**Concurrent Routes**

The **LRS Precision Location** command also handles *Concurrent* Routes.
Concurrent Routes are defined as having multiple routes on the same
roadbed, and in the GeoMedia Transportation Manager product, this is
accomplished by allowing multiple overlapping LRM segments linked to the
same datum. A priority field has been added to the LRM feature class as
a means to distinguish overlaps. When moving the cursor along a route
that has overlaps, the readout will be from the overlap with the highest
priority.

``` preformatted-small
```

1.  Open the GeoWorkspace connected to the data source containing the
    linear referenced network.

2.  Select **Toolbox \> LRS \> LRS Precision Location** (GeoMedia) or
    **LRS \> LRS \> Precision Location** (GeoMedia Transportation
    Manager**)** to open the **[LRS Precision
    Location](lrs_precision_location_dialog_box.htm "LRS Precision Location Dialog Box"){#h131770
    .jumptemplate target="_self"}** dialog box.

3.  From the LRS features drop-down list, select the appropriate linear
    network feature class, category, or query to be used for performing
    LRS Key-in or Readout.

4.  Select the appropriate model from the **LRS model** drop-down list.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If the GeoMedia
    Transportation product is available, the **LRS model** drop-down
    list and the LRS properties are automatically filled out when a
    Display LRM query is selected.  These restored properties are not
    directly editable.  They are defined using the GeoMedia
    Transportation Manager **LRS Metadata Definition** command.

5.  Click the **Properties** button for **LRS model** to open the **[LRS
    Properties](lrs_properties_dialog_box.htm "LRS Properties Dialog Box"){#h504748
    .jumptemplate target="_self"}** dialog box.

6.  In the **LRS key fields**, select the **Primary**, **Secondary**,
    **Tertiary**, and **Quaternary** keys of the LRS feature class for
    as many keys as you use.

7.  In the **LRS unit** field, select the unit for the measures of this
    LRS feature class.

8.  In the **LRS definition fields**, if you selected a Measure model
    type, select the names of the **Begin measure** and **End measure**
    from the drop-down lists.

    If you selected a *Duration* model type, select the names of the
    **Begin measure** and **Duration** (length) from the drop-down
    lists.  

    If you selected an *Internal Marker* model type, select the names of
    the **Begin marker** and **End marker** (End marker is optional)
    from the drop-down lists

9.  *Optional*:  In the **Geometry reversed** field, select the Boolean
    (true or false) field name that defines whether to use the
    digitizing direction of each linear feature as its direction
    (Geometry Reversed is False) or to assume that the direction of the
    linear feature is the opposite of its digitizing direction (Geometry
    Reversed is True).  This field is optional and, if not used, it is
    assumed that the digitizing direction of each linear feature is its
    direction of increasing measures.

10. Select a **Geometric length** option, **2D** (the default) or
    **3D**. Selecting **3D** makes three-dimensional geometric
    measurements be taken into consideration when performing linear
    referencing.

11. Click **OK** after setting the appropriate values or **Cancel** to
    discard your changes.

    If, in Step 4, you picked an LRS model that uses external measure
    markers, continue with the following step.  If not, skip to Step 19.

12. In the **Marker features** section of the **LRS Precision Location**
    dialog box, select the appropriate marker feature from the drop-down
    list and click **Properties** to open the **[Marker
    Properties](marker_properties_dialog_box.htm "Marker Properties Dialog Box"){#h504749
    .jumptemplate target="_self"}** dialog box.

13. In the **Marker key fields**, select the **Primary**, **Secondary**,
    **Tertiary**, and **Quaternary** keys of the Marker feature class
    for as many keys as you use.

14. In the **Name** drop-down list, select the marker name for the
    Marker feature class.

15. In the **Measure** drop-down list, select the measure for the Marker
    feature class.

16. In the **Marker unit** drop-down list, select the unit of measure
    for the Marker feature class.

17. Click **OK** after setting the appropriate values or **Cancel** to
    discard your changes and to return to the **LRS Precision Location**
    dialog box.

18. If you are using one of the LRS Models that makes use of Markers
    (**LRS Measure With Internal Measure Markers**, **LRS Measure With
    External Measure Markers**, **LRS Duration With Internal Measure
    Markers** or **LRS Duration With External Measure Markers**), select
    one of the two **Marker measure options for Readout** options:
     **Positive or negative offset from nearest marker** or **Positive
    offset only**.

19. Select the size of the **LRS Keys Field** and the **Measures and
    Markers Field** from the drop-down lists.

20. Select the **Point style settings** as follows:

    - Check **Display point on mouse move** to display a point on a
      mouse move.
    - Check **Display point on mouse click** to display a point on a
      mouse click.
    - Check **Display point on key-in** to display a point on key-in.

    The corresponding **Style** buttons display a default point style,
    which you can change by clicking the appropriate **Style** button.

21. Check the **Display Readout dialog for multiple LRS features** check
    box if you want to display the **[LRS
    Readout](lrs_readout_dialog_box.htm "LRS Readout Dialog Box"){#h131776
    .jumptemplate target="_self"}** dialog box on mouse click when there
    are multiple LRS features within the tolerance zone at the specified
    point on the map.

22. Check the **Display errors** check box to display any errors on
    mouse click that may be found while trying to specify the point on
    the map window.

23. Click **OK**.

    The dialog box is dismissed, and the **[LRS Precision
    Location](lrs_precision_location_dockable_control.htm "LRS Precision Location Dockable Control"){#h504755
    .jumptemplate target="_self"}** [dockable
    control](lrs_precision_location_dockable_control.htm "LRS Precision Location Dockable Control"){#h504755_2
    .jumptemplate target="_self"} is displayed.

24. You can display the **LRS Precision Location Options** dialog box
    again by clicking the first dialog box button on the dockable
    control (the tooltip displays as *LRS Definition and marker measure
    options for readout*).  This dialog box lets you change the LRS
    model, LRS feature, LRS Properties, the Marker measure options, LRS
    Keys field size, Measure and Markers field size, point style
    settings, and/or Readout options on mouse click.

25. Click the **LRS Readout display options** button (the down arrow
    button) to the right end of the **LRS Precision Location** control,
    and check the readout options you want.

26. With the **Update LRS position on mouse move** option or the
    **Update LRS position on click** option, a point is displayed (or
    not) based on the symbology chosen in Step 20.  LRS keys are
    displayed in the first field separated by commas.  The measure is
    displayed in the second field.  If the LRS Model selected was one of
    the Marker models, the measure is followed by a comma, the marker
    name, a colon, and the offset distance.

27. When there are multiple LRS features within the tolerance zone at
    the specified point on the map, the **LRS Readout** dialog box is
    displayed based on the selection made in Step 21. You can click
    **Previous** and **Next** to scroll through the various readout
    possibilities found within the tolerance zone.

28. You can also use the **LRS Precision Location** control to supply
    data points to other commands.  First enter whatever GeoMedia
    command you want (for example, **Insert Feature**).  Next select the
    **LRS Keyin** button at the far right of the **LRS Precision
    Location** dockable control.

29. Type the **Input LRS Key Values** and **Input Location Values** into
    the **LRS Keyin** dialog box.  Click **Apply** when you are ready to
    process your typed values.  The point defined by your LRS reference
    is supplied to the GeoMedia command just as if you had clicked in
    the map window.  Repeat to create additional points.  Click
    **Close** to exit the **LRS Keyin** dialog box.

30. To exit **LRS Precision Location** and to dismiss the dockable
    control, select the **LRS Readout display options** button to the
    right end of the **LRS Precision Location** dockable control; then
    select **Exit LRS Precision Location**.

+-----------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                    |
|                                                                             |
| [Linear Referencing](131914.htm){target="_self"}                            |
|                                                                             |
| [Working with the Dynamic Segmentation                                      |
| Command](working_with_the_dynamic_segmentation_command.htm){target="_self"} |
+-----------------------------------------------------------------------------+
