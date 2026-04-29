#### Combining Features {#t131759 .heading4}

The **Union** command lets you combine multiple sets of features from
different sources, having different schemas, into a single set of
features for analysis and integration.

The functionality of this command parallels the union capability
provided by SQL and most relational database management systems.  A
union provides the ability to record-wise append multiple tables/views
(relations) in query results to create an output that is the logical
union of the input.  It can be thought of as appending together the
records of many source inputs.  In this sense, it is the record-wise
equivalent to the column-wise concatenation provided by the **Join**
command capability.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}This command performs a relational
union of the chosen sets of features.  It does not perform a geometric
union of features.

Specifically, with this command you can perform the following:

- Select multiple sets of features.
- Select the output schema mode.
- Control the order of the features in the output query.
- Select, rename, and reorder output fields.

You can select multiple sets of features for output, but you must select
at least two to use this command.

The following three output schema modes are available:

- Schema of the first selected features --- The output fields are
  determined by the first of the selected features.
- Union of schemas from all selected features --- The output fields are
  determined by all the features.  The field appears in the resultant
  query if it is in at least one of the selected features.
- Intersection of schemas from all selected features --- The output
  fields are determined by all the features.  The field appears in the
  resultant query if it is in all the selected features.

This command also resolves conflicts arising due to coordinate system
mismatch.  In determining a match in geometry fields, the coordinate
system definition of the fields is disregarded -- in other words, fields
are allowed to form a union despite a difference in coordinate system.

You can also edit union queries through the
**[Queries](managing_queries.htm "Managing Queries"){#h131752
.jumptemplate target="_self"}** command.  To do this, you first select a
union query from the list of queries displayed on the **Queries** dialog
box and then click **Properties**. This displays the following form of
the **Queries Properties** dialog box, which you complete with a
workflow similar to that used with the **Advanced** dialog box and the
**Attributes of** **\<feature name\>** dialog box.

1.  Select **Analysis \> Attribute \> Union**.

2.  On the **[Union](union_dialog_box.htm "Union Dialog Box"){#h131756
    .jumptemplate target="_self"}** dialog box, select the appropriate
    node(s) and/or feature check boxes in the **Union features in**
    list.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}If you want to
    output all sets of features beneath a node in the tree, check the
    parent node.  Similarly, if you uncheck the parent node, all the
    subordinate nodes are unchecked.  Also, each feature node has a
    bitmap associated with it that indicates the geometry type (when
    known). Certain sets of features simply show a query bitmap.

3.  *Optional:*  Click **Attributes**..

4.  Select the appropriate **Attributes** check box(es).

5.  Reorder the attributes (use the arrow buttons and/or
    **Select/Unselect All** buttons) and/or **Rename** (click **Rename**
    and use the **[Rename
    Attribute](rename_attribute_dialog_box.htm "Rename Attribute Dialog"){#h131075
    .jumptemplate target="_self"}** box); then click **OK** on the
    **Attributes of** **\<feature name\>** dialog box.

6.  *Optional:*  Click **Advanced**, which is enabled when you check at
    least two nodes in the **Union features in** list.

7.  On the **Advanced** dialog box, select the appropriate **Output
    schema mode**, reorder the feature classes/categorized
    features/queries/reference feature as needed by using the arrow
    buttons, and then click **OK**.

8.  *Optional:*  Click **Attributes**, which is visible only in query
    edit workflows.  Follow the workflow on the **Attributes of**
    **\<feature name\>** dialog box in Step 3.

9.  *Optional:*  Change the default query name, and/or type a
    description in the **Output union as query** fields.

10. Verify that the **Display in map window** check box is checked, and
    change in the **Map window name** field, if appropriate, the map
    window in which to display the merge.

    OR

    To not display the merge in a map window, uncheck the **Display in
    map window** check box.

11. *Optional:*  Click **Style**, and change the default style on the
    **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
    .jumptemplate target="_self"}** dialog box.

12. Verify that the **Display in data window** check box is checked, and
    change in the **Data window name** field, if appropriate, the data
    window in which to display the merge.

    OR

    To not display the nongraphic attributes of the merge in a data
    window, uncheck the **Display in data window** check box.

13. Click **OK** to generate the attribute selection query.

### Editing Union Queries through the Queries Command {#editing-union-queries-through-the-queries-command .heading3}

You can also edit union queries through the
**[Queries](managing_queries.htm "Managing Queries"){#h131752_2
.jumptemplate target="_self"}** command.  To do this, you first select a
union query from the list of queries displayed on the **Queries** dialog
box and then you click **Properties**. This displays the **[Query
Properties](query_properties_dialog_box.htm "Query Properties Dialog Box"){#h131691
.jumptemplate target="_self"}** dialog box, from which you can edit the
selection following a workflow similar to that used with the
**Advanced** dialog box and the **Attributes of \<feature name\>**
dialog box.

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
| Intersection](using_spatial_intersection.htm){target="_self"}         |
|                                                                       |
| [Using Spatial                                                        |
| Difference](using_spatial_difference.htm){target="_self"}             |
|                                                                       |
| [Selecting Attributes](selecting_attributes.htm){target="_self"}      |
+-----------------------------------------------------------------------+
