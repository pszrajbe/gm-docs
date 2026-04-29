#### Defining Queries from Select Sets {#t131885 .heading4}

**Select Set to Query** lets you build a query from the contents of a
select set.  Only a single feature class or query from the select set
may appear in the output query.  If the select set has multiple feature
classes or queries, you must choose one.

If a feature class or query in the select set is invalid, it will not
appear in the list of available features.  Some examples of invalid
features and queries are features without primary keys and queries which
are the result of disparate features (for example a Join).  Due to an
internal systems limitation, query names will not appear in the list of
available features.  If a query is in the select set, its **base**
feature class will appear in the list.  For example, instead of
\"Geometry Information About States\", you would see \"States\".

The resulting query is a snapshot of the select set at the time you run
the command.  Any subsequent changes made in the select set do not
affect any queries previously created from the select set.  The
resulting query is appended to the query folder, and you may optionally
display the results to a data window and/or map window.

1.  Select **Analysis \> Attribute \> Select Set to Query**.

2.  On the **Select Set to Query** dialog box, choose a feature class
    from the **Select features from** drop-down list.

3.  Enter a name, and, optionally, a description of the query.

4.  Verify that the **Display query in data window** check box is
    selected, and change in the **Data window name** field, if
    appropriate, the data window in which to display the query results.

    OR

    To **not** display the nongraphic attributes of the query results in
    a data window, select the **Display query in data window** check box
    to remove the checkmark.

5.  Verify that the **Display query in map window** check box is
    checked, and change in the **Map window name** field, if
    appropriate, the map window in which to display the query results.

    OR

    To **not** display the query results in a map window, click the
    **Display query in map window** box to remove the checkmark.

6.  *Optional:*  Click **Style**, and change the default style on the
    **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
    .jumptemplate target="_self"}** dialog box.

7.  Click **OK**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If you do not select either a map
window or a data window, the query is only appended to the query folder.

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
