#### Working with the Dynamic Segmentation Command {#t131763 .heading4}

*Dynamic Segmentation* is the process of generating geometry for events
(event features) based on a Linear Referencing System (LRS).  Event
features contain sufficient LRS information such that they can be
dynamically segmented to produce geometry based on an LRS feature class.
 Typically, events do not contain geometry, so they cannot be displayed
in a map window unless dynamic segmentation is performed.  Events can be
in a variety of formats.

The validation and correction of anomalies in the LRS should be
performed before the **Dynamic Segmentation** command is used.  This
ensures that the proper analysis results are returned.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}*Measurement Reference Space* is a
Coordinate System setting that is copied from the GeoWorkspace to the
underlying objects behind the scene by the respective command. It allows
you to specify a measurement reference space to calculate the geometry
measures. The command honors the reference space setting specified on
the **Units and Formats** tab of the **GeoWorkspace Coordinate System**
dialog box.

To Perform Dynamic Segmentation

1.  Open a GeoWorkspace; then connect to the warehouse containing the
    linear feature class to be used for dynamic segmentation.  If the
    event feature class is in a different warehouse, make a connection
    to that warehouse also.

2.  Select **Analysis \> Utilities \> Dynamic Segmentation** (GeoMedia)
    or **LRS \> Events \> Dynamic Segmentation** (GeoMedia
    Transportation Manager) to open the **[Dynamic
    Segmentation](dynamic_segmentation_dialog_box.htm "Dynamic Segmentation Dialog Box"){#h504759
    .jumptemplate target="_self"}** [dialog
    box](dynamic_segmentation_dialog_box.htm "Dynamic Segmentation Dialog Box"){#h504759_2
    .jumptemplate target="_self"}.

3.  On the **[Dynamic
    Segmentation](dynamic_segmentation_dialog_box.htm "Dynamic Segmentation Dialog Box"){#h131764
    .jumptemplate target="_self"}** dialog box, select the appropriate
    linear network feature class, category, or query to be used for
    dynamic segmentation from the **LRS features** drop-down list.

4.  Select the appropriate model from the **LRS Model** drop-down list.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If the GeoMedia
    Transportation product is available, the **LRS Model** drop-down
    list and the LRS properties are automatically filled out when a
    Display LRM query is selected.  These properties are not directly
    editable.  They are defined using GeoMedia Transportation's LRS
    Metadata Definition command.

5.  Click the **Properties** button under the **LRS model** drop-down
    list to open the **[LRS
    Properties](lrs_properties_dialog_box.htm "LRS Properties Dialog Box"){#h131766
    .jumptemplate target="_self"}** dialog box.

6.  In the **LRS key fields** drop-down lists, select the **Primary**,
    **Secondary**, **Tertiary**, and **Quaternary** keys of the LRS
    feature class for as many keys as you use.

7.  Select a **Geometric length** option, **2D** (the default) or
    **3D**. Selecting **3D** makes three-dimensional geometric
    measurements be taken into consideration when performing linear
    referencing.

8.  In the **LRS unit** drop-down list, select the unit for the measures
    of this LRS feature class.

9.  In the **LRS definition fields** drop-down lists, select the names
    of the **Start measure** and **End measure** if you selected a
    **Measure** model type.

    If you selected a *Duration* model type, select the names of the
    **Start measure** and **Duration** (length).

    If you selected an *Internal Marker* model type, select the names of
    the **Begin marker** and optional **End marker**.

10. In the **Geometry reversed** drop-down list, select the Boolean
    (true or false) name that defines whether to use the digitizing
    direction of each linear feature as its direction (Geometry Reversed
    is False) or to assume that the direction of the linear feature is
    the opposite of its digitizing direction (Geometry Reversed is
    True).  This field is optional and, if not used, it is assumed that
    the digitizing direction of each linear feature is its direction of
    increasing measures.

11. Click **OK** after setting the appropriate values or **Cancel** to
    discard your changes and to return to the **Dynamic Segmentation**
    dialog box.

    If, in Step 4, you picked an LRS model that uses external measure
    markers, continue with the following step.  If not, skip to Step 18.

12. Click the **Properties** button under the **Marker features**
    drop-down list to open the **[Marker
    Properties](marker_properties_dialog_box.htm "Marker Properties Dialog Box"){#h131772
    .jumptemplate target="_self"}** dialog box.

13. In the **Marker key fields** drop-down lists, select the
    **Primary**, **Secondary**, **Tertiary**, and **Quaternary** keys of
    the Marker feature class for as many keys as you use.

14. In the **Name** drop-down list, select the marker name for the
    Marker feature class.

15. In the **Measure** drop-down list, select the measure for the Marker
    feature class.

16. In the **Unit** drop-down list, select the unit of measure for the
    Marker feature class.

17. Click **OK** after setting the appropriate values or **Cancel** to
    discard your changes and to return to the **Dynamic Segmentation**
    dialog box.

18. Select the appropriate **Event feature** option (**LRM based** or
    **Datum based**).

19. Select the connection and event feature class category or query to
    be dynamically segmented from the **Event feature** drop-down list.

20. *Optional*:  Click **Filter** to filter event features by specifying
    a filter string on the **Filter** dialog box to select a subset of
    event features.

21. In the **Event feature** section of the **Dynamic Segmentation**
    dialog box, click **Properties**.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}Only those
    attributes selected in the **Attributes** dialog box are populated
    in the **Key fields** and **Measure fields**.  If you display the
    **Properties** dialog box before the **Attributes** dialog box, all
    the attributes are populated.

22. Select the appropriate **Event type** option on the **Event
    Properties** dialog box.

23. Select the appropriate **Event reference type** option.

24. In the **Key fields** drop-down lists, select the **Primary**,
    **Secondary**, **Tertiary**, and **Quaternary** keys of the Event
    feature class for as many keys as you use.

25. In the **Measure fields** drop-down lists, select the available
    names that are appropriate for your selection of the **Event type**
    and the **Event reference type**.

26. In the **Unit** drop-down lists, select the unit for the event
    feature class (the default is the unit you set for the **Distance**
    on the **Units and Formats ([Units and Formats Tab in GeoMedia
    Professional and GeoMedia
    Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
    .jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
    Essentials and GeoMedia
    Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
    .jumptemplate target="_self"})** tab of the **GeoWorkspace
    Coordinate System** dialog box).

27. If your **Event reference type** is **Coordinate**, continue with
    the next step to set the coordinate system information for the
    selected events.  If not, go to Step 33.

28. Click **Browse** in the **Event coordinate system** section to
    locate and then to select an existing coordinate system file (*.csf*
    file) from the **Browse for Coordinate System File** dialog box.

    OR

    Click **Define/Modify Coordinate System** to define a new coordinate
    system file.

29. Select the **Coordinate system type**, and set or modify the
    coordinate system.

    If you want to use the coordinate system from the current
    GeoWorkspace, you can do this by first saving it to a *.csf* file by
    selecting **Home \> Properties and Information \> Coordinate
    System** from the (GeoMedia).  This displays the **GeoWorkspace
    Coordinate System** dialog box on which you click **Save As** and
    then assign it a filename and location.

30. Click **OK** after setting the appropriate values or **Cancel** to
    discard your changes and to return to the **Marker Properties**
    dialog box.

31. If your **Event reference type** is **Coordinate**, type a numeric
    value for the coordinate tolerance in the **Coordinate tolerance**
    field (the unit for this value is the one you set for the
    **Distance** on the **Units and Formats** tab of the **GeoWorkspace
    Coordinate System** dialog box).

32. Click **OK** after setting the appropriate values or **Cancel** to
    discard your changes.  You are returned to the **Dynamic
    Segmentation** dialog box.

33. In the **Event feature** section of the dialog box, **click
    Attributes**.

34. On the **Attributes** dialog box, select those attributes that you
    want reflected in the output query (you can use **Select All** and
    **Unselect All** to speed this process).

35. *Optional*:  Use the up, down, move first, and move last arrow
    buttons to specify the position of an attribute in the output,
    and/or click **Rename** to change the name of an attribute in the
    list (Attributes specified for the **Key fields** and **Measure
    fields** cannot be renamed.).

36. Click **OK** after setting the appropriate values and to return to
    the **Dynamic Segmentation** dialog box.

37. Click **Advanced Display Settings**.

38. On the **Advanced Display Settings** dialog box, check the **Compute
    occurrence** **value** check box to calculate the result with
    occurrences; then type a positive measurement tolerance and select a
    proper unit.

    AND/OR

    Check the **Attribute** check box to display the results with an
    offset from an attribute field; then type an appropriate scale and
    select a proper unit.

    On the **Advanced Display Settings** dialog box, check the **Offset
    \> Constant** check box to display the result with a constant
    offset; then type a value, and select a proper unit.

39. If the event is a point type, the **Point Rotation** section is
    enabled.
    - Check the **Align to LRS** check box if you want the displayed
      result to be aligned to the LRS feature.
    - Check the **Angle** check box if you want to display the result in
      a fixed angle; then type an appropriate value, and select a
      corresponding unit.
    - Check the **Attribute** check box if you want to display the
      result in an angle from an attribute field; then select an
      attribute.

40. Click **OK** after setting the appropriate values, or **Cancel** to
    discard your changes and to return to the **Dynamic Segmentation**
    dialog box.

41. In the **Output results as query** field on the **Dynamic
    Segmentation** dialog box, accept the default, or type another query
    name in the **Query name** field, and, optionally, type a
    description in the **Description** field.

42. To see the results in a map window, make sure that the check box to
    the left of the **Display results in map window** field is checked
    and that the appropriate **Map window name** is selected.

43. *Optional*:  Click **Style** to define the display settings for the
    results in the map window.

44. To see the results in a data window, make sure that the check box to
    the left of the **Display results in data window** field is checked
    and that the appropriate **Data window name** is selected.

45. When you have made the appropriate settings, click **OK**.

46. When the results are returned, you can tile the windows vertically.

47. After reviewing the result, you can change the advanced display
    settings by editing the query.  Do this by first selecting
    **Analysis \>**\
    **Attribute \> Queries** (GeoMedia).

48. On the
    **[Queries](queries_dialog_box.htm "Queries Dialog Box"){#h131687
    .jumptemplate target="_self"}** dialog box, select the query
    generated by the **Dynamic Segmentation** command, and then click
    **Properties**.

49. In the **[Query
    Properties](query_properties_(dynamic_segmentation)_dialog_box.htm "Query Properties (Dynamic Segmentation) Dialog Box"){#h131760
    .jumptemplate target="_self"}** dialog box, edit the **Query name**,
    the **Description**, and the **Advanced Display Settings**; then
    click **OK**. 

    The results of the query are changed according to your new input.

+-------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                      |
|                                                                               |
| [Linear Referencing](131914.htm){target="_self"}                              |
|                                                                               |
| [Working with the LRS Precision Location                                      |
| Command](working_with_the_lrs_precision_location_command.htm){target="_self"} |
+-------------------------------------------------------------------------------+
