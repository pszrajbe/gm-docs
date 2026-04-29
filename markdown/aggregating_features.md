#### Aggregating Features {#t131015 .heading4}

The **Aggregation** command lets you copy attributes from features in
one feature class (the *detail* feature class) to related features in
another feature class (the *summary* feature class) in the form of a
dynamic query.  The process aggregates detail feature class attributes
into the summary feature class.  Both summary and detail feature classes
can be point, linear, area, compound, and nongraphic, but not graphic
text or image.  The output aggregation is a query, which is stored in
the GeoWorkspace and can be displayed in the map and/or data window.
 All summary attributes will be included in the resultant query while
only the calculated attributes from the detail feature class are
included.

There are three possible types of aggregation, based on the merge
criteria:  attribute based, spatially based, or both. For more
information on spatial operators, see [Spatial Operators for
Queries](spatial_operators_for_queries.htm "Spatial Operators for Queries"){#h131703
.jumptemplate target="_self"}.

1.  Select **Analysis \> Analytical \> Aggregation**.

2.  Select a summary feature class or query from the **Aggregate to
    summary features in** drop-down list.

3.  Select a detail feature class or query from the **From detail
    features in** drop-down list.

4.  *Optional:*  On the **Spatial Aggregation** tab, check the
    **Aggregate where summary features** check box; then select the
    appropriate spatial operator from the drop-down list.

5.  *Optional:*  On the **Attribute Aggregation** tab, select the
    attribute pair(s) from the **Summary attributes** and **Detail
    attributes** lists; then click the down arrow to add the attribute
    pair(s) to the **Selected attribute pairs** list.

6.  *Optional*:  On the **Output** tab, select an operator from the
    **Resolution operator** drop-down list.

7.  On the **Output** tab, click **New** and define at least one output
    functional attribute on the **[Functional
    Attribute](functional_attribute_dialog_box.htm "Functional Attribute Dialog"){#h131008
    .jumptemplate target="_self"}** dialog box.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} In defining a
    functional attribute, you can use the buttons to the right of the
    **Output functional attributes** field or the **Functional
    Attributes** right-click menu.  The menu contains shortcuts for
    creating common functional attribute definitions.

8.  *Optional:*  Change the default query name and/or type a description
    in the **Output aggregation as query** fields.

9.  Verify that the **Display aggregation in map window** check box is
    checked, and change in the **Map window name** field, if
    appropriate, the map window in which to display the aggregation.

    -OR-

    To **not** display the aggregation in a map window, uncheck the
    **Display query in map window** check box.

10. *Optional:*  Click **Style**, and change the default style on the
    **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
    .jumptemplate target="_self"}** dialog box.

11. Verify that the **Display aggregation in data window** check box is
    checked, and change in the **Data window name** field, if
    appropriate, the data window in which to display the aggregation.

    -OR-

    To **not** display the nongraphic attributes of the aggregation in a
    data window, uncheck the **Display aggregation in data window**
    check box.

12. Click **OK** to generate the aggregation.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Queries](131874.htm){target="_self"}                                 |
|                                                                       |
| [What is a Query?](what_is_a_query.htm){target="_self"}               |
|                                                                       |
| [Defining an Attribute Filter                                         |
| Query](defining_an_attribute_filter_or_.htm){target="_self"}          |
|                                                                       |
| [Defining a Spatial Query](198458.htm){target="_self"}                |
|                                                                       |
| [Defining Query Filters](defining_query_filters.htm){target="_self"}  |
|                                                                       |
| [Defining a Native                                                    |
| Query](defining_a_native_query.htm){target="_self"}                   |
|                                                                       |
| [Defining Queries from Select                                         |
| Sets](defining_queries_from_select_sets.htm){target="_self"}          |
|                                                                       |
| [Managing Queries](managing_queries.htm){target="_self"}              |
|                                                                       |
| [Displaying a Query](displaying_a_query.htm){target="_self"}          |
|                                                                       |
| [Merging Feature Classes and                                          |
| Queries](merging_feature_classes_and_queries.htm){target="_self"}     |
|                                                                       |
| [Clearing Queries from a Map                                          |
| Window](clearing_queries_from_a_map_wind.htm){target="_self"}         |
|                                                                       |
| [Editing a Query](editing_a_query.htm){target="_self"}                |
|                                                                       |
| [Deleting a Query](deleting_a_query.htm){target="_self"}              |
|                                                                       |
| [Unloading Queries](unloading_queries.htm){target="_self"}            |
|                                                                       |
| [Creating a Join](creating_a_join.htm){target="_self"}                |
|                                                                       |
| [Using Spatial                                                        |
| Intersection](using_spatial_intersection.htm){target="_self"}         |
|                                                                       |
| [Using Spatial                                                        |
| Difference](using_spatial_difference.htm){target="_self"}             |
|                                                                       |
| [Selecting Attributes](selecting_attributes.htm){target="_self"}      |
|                                                                       |
| [Combining                                                            |
| Features](combining_feature_classes_queries.htm){target="_self"}      |
+-----------------------------------------------------------------------+
