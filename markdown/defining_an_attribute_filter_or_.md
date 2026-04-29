#### Defining an Attribute Filter Query {#t131876 .heading4}

You can use the **Attribute Query** command to request information from
the database about one feature class or query. You can define a query on
a feature class or on another query in the active GeoWorkspace.\
 \

Defining an Attribute Filter Query

1.  Select **Analysis \> Attribute \> Attribute Query**.

2.  From the **Select features in** drop- down list on the **[Attribute
    Query](attribute_query_dialog_box.htm "Attribute Query Dialog Box"){#h131693
    .jumptemplate target="_self"}** dialog box, select a feature class
    or query.

3.  Select the feature class or the query from the list.

4.  Click **Filter** to select attributes of the feature class to be
    queried, or type the appropriate SQL statement in the **Filter**
    box. See [Defining Query
    Filters](defining_query_filters.htm "Defining Query Filters"){#h131877
    .jumptemplate target="_self"} for more information.

5.  From the **Attribute** box, select the
    [attribute](javascript:toggleInline('130934') "attribute"){#h130934
    .expandinginlinetemplate target="_self"}[ A column or field in a
    database table; nongraphic information stored in a table and linked
    to a feature.]{#d130934 .expandinginline style="display:none"} you
    want to use for the query, and click the down arrow button.

6.  From the **Operators** section, select the operator you want to use
    for the query. The button operators are the same for all warehouses.
    The operators that you access from the drop-down list vary depending
    on the type of warehouse
    [connection](javascript:toggleInline('130801') "connection"){#h130801
    .expandinginlinetemplate target="_self"}[ The link between a
    GeoWorkspace and a warehouse.]{#d130801 .expandinginline
    style="display:none"} .

7.  Type a value in the text box below the **Show values** button, or
    click the **Show values** button to display the list of valid values
    for the selected attribute.

    A message might appear to notify you that processing may take longer
    for large datasets. (The appearance of this message box depends on
    the options you have selected from the **Query** tab of the
    **[Options](options_dialog_box.htm "Options Dialog Box"){#h130886
    .jumptemplate target="_self"}** dialog box.)

8.  When the list of values appears, select a value from the list, and
    click the down arrow button.

9.  Type a new name for the query if you do not want to use the default
    name.

10. Click **OK** on the **Filter** dialog box.

11. *Optional:* Type a description of the query in the **Description**
    text box.

12. Verify that the **Display query in map window** check box is
    selected and change in the **Map window name** field, if
    appropriate, the map window in which to display the query results.

    OR

    Select the **Display query in map window** check box to remove the
    checkmark so that the query results will not be displayed in the map
    window.

13. *Optional*: Click **Style**, and change the default style on the
    **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
    .jumptemplate target="_self"}** dialog box.

14. Verify that the **Display query in data window** box is checked, and
    change in the **Data window name** field, if appropriate, the data
    window in which to display the query results.

    OR

    Select the **Display query in data window** check box to remove the
    checkmark so that the query results will not be displayed in the map
    window.

15. On the **Attribute Query** dialog box, click **OK**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- If you close a warehouse connection containing a feature class used in
  a query, the data is removed from the window but the
  [legend](javascript:toggleInline('130797') "legend"){#h130797
  .expandinginlinetemplate target="_self"}[ The interactive control
  center that determines what is displayed in the map window. Through
  the legend, you control which map objects are displayed in the map
  window and how they look.]{#d130797 .expandinginline
  style="display:none"} is not affected.
- Using this command clears the existing select set.
- If you add, change, or delete features in a warehouse, your query may
  be affected. Attribute filter query results update automatically if
  the results are displayed in any window when changes are made. If
  query results are not displayed when changes are made, attribute
  filter queries update when you display them from the **Queries**
  dialog box.
- Changes to the feature class definition may invalidate your query. In
  such cases, attribute filter query results are removed from any map or
  data window. An error message appears when you display a query that
  has been made invalid. You can edit the query to make it valid.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Queries](131874.htm){target="_self"}                                 |
|                                                                       |
| [What is a Query?](what_is_a_query.htm){target="_self"}               |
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
