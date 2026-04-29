#### Using Spatial Intersection {#t131883 .heading4}

Use **Spatial Intersection** to do spatial overlays on two features to
find the overlapping areas, or areas of coincidence. After you choose
two input features to intersect and the type of spatial operation to
perform, the results are output as a new query. The input features can
be a point, a line, an area, or combinations of these feature types. You
can output the results to a map window and/or data window. The resulting
areas of coincidence may be whole features or portions of features,
depending on the geometry and the selected operator.

1.  Select **Analysis \> Spatial \> Spatial Intersection**.

2.  On the **[Spatial
    Intersection](spatial_intersection_dialog_box.htm "Spatial Intersection Dialog Box"){#h131720
    .jumptemplate target="_self"}** dialog box, select the first feature
    class from the top **Features in** drop-down list.

3.  *Optional*:  Click **Filter** to define an attribute filter for the
    selected feature class on the **Attribute Query** dialog box.

4.  *Optional*:  Change the default spatial operator in the **That**
    drop-down list; then verify the operator in the illustration below
    the operator field.

5.  Select the second feature class from the bottom **Features in**
    drop-down list.

6.  *Optional*:  Click **Filter** to define an attribute filter for the
    selected feature class on the **Attribute Query** dialog box.

7.  *Optional*: Change the default query name in the **Query name**
    field, and enter a query description in the **Description** field.

8.  To display the new spatial intersection in a map window, verify that
    the **Display intersection in map window** check box is selected.

9.  If appropriate, in the **Map window name** field, change the default
    active map window in which to display the spatial intersection.

10. *Optional*: Click **Style**, and change the display style using the
    **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
    .jumptemplate target="_self"}** dialog box.

11. To display the nongraphic attributes of the new spatial
    intersection, verify that the **Display intersection in data
    window** check box is checked.

12. If appropriate, in the **Data window name** field, change the
    default new data window in which to display the new spatial
    intersection.

13. Click **OK**.

    The new spatial intersection is generated and displayed in the
    specified map window and/or data window.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Attribute filtered spatial queries
cannot be run against the results of a **Spatial Intersection** unless
the results are first output to a feature class.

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
| [Aggregating Features](aggregating_features.htm){target="_self"}      |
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
| Difference](using_spatial_difference.htm){target="_self"}             |
|                                                                       |
| [Selecting Attributes](selecting_attributes.htm){target="_self"}      |
|                                                                       |
| [Combining                                                            |
| Features](combining_feature_classes_queries.htm){target="_self"}      |
+-----------------------------------------------------------------------+
