#### Creating a Join {#t131891 .heading4}

A join is a type of query that extracts selected data from two tables
that have at least one common field and combines it into a new table.
Use the **Join** command to perform multi-field
[joins](javascript:toggleInline('131892') "join"){#h131892
.expandinginlinetemplate target="_self"}[ A join allows you to create a
relationship between two feature classes or queries, so that attributes
of each can be shared between them in a single resulting query]{#d131892
.expandinginline style="display:none"} on feature classes and queries.
This allows you to create a relationship between two feature classes or
queries so that attributes of each can be shared between them in a
single resulting query. You specify which feature classes or queries to
join, which attributes within those feature classes or queries to join
on, and what type of join operation to perform.

You can also select and rename output columns in a join query through
the **[Output
Attributes](output_attributes_dialog_box.htm "Output Attributes Dialog Box"){#h131073
.jumptemplate target="_self"}** dialog box, which lists all the
attributes.  This enables you to see the final resulting fields and to
manipulate the field names and the order of the fields.  

![](o317555.png){#f317555 .hgdalloutputslinkedgeomediatemplate
height="378" width="616" vspace="0" hspace="0" align="bottom"
border="0"}

1.  Select **Analysis \> Attribute \> Join**.

2.  Use the **Left side of join** drop-down list to select the left
    feature class or query.

3.  Use the **Right side of join** drop-down list to select the right
    feature class or query.

4.  From the left **Available attributes** list box, select the left
    feature class or query attribute on which to create a join.

5.  From the right **Available attributes** list box, select the right
    feature class or query attribute on which to create a join.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}When you hover over
    an entry in either list, a tooltip is displayed indicating the name
    of the field.

6.  Click the **Add** arrow to add the attribute pair to the **Selected
    attribute pairs** list box.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}To remove an
    attribute pair, select it from the **Selected attribute pairs** list
    and click the **up** arrow.

7.  Repeat Steps 4 through 6 to add additional attributes on which to
    join.

8.  **Optional:**  Click **Attributes** to rename (click **Rename**)
    and/or to reorder the attributes (using the arrow buttons and/or
    **Select**/**Unselect All** buttons to aid the selecting/unselecting
    process).

9.  Select the type of join to perform. The available join types are
    [inner
    join](javascript:toggleInline('131894') "inner join"){#h131894
    .expandinginlinetemplate target="_self"}[ A join in which rows are
    joined only if the value from the left field matches the
    corresponding value in the right field. Any rows from the left or
    right feature class that do not match are not joined.]{#d131894
    .expandinginline style="display:none"} , [left outer
    join](javascript:toggleInline('131896') "left outer join"){#h131896
    .expandinginlinetemplate target="_self"}[ A join in which all rows
    from the left feature class are preserved. However, only matching
    rows from the right feature class are preserved. Any rows from the
    right feature class that do not match are not joined.]{#d131896
    .expandinginline style="display:none"} , [right outer
    join](javascript:toggleInline('131898') "right outer join"){#h131898
    .expandinginlinetemplate target="_self"}[ A join in which all rows
    from the right feature class are preserved. However, only matching
    rows from the left feature class are preserved. Any rows from the
    left feature class that do not match are not joined.]{#d131898
    .expandinginline style="display:none"} , and [full outer
    join](javascript:toggleInline('131900') "full outer join"){#h131900
    .expandinginlinetemplate target="_self"}[ A join in which all rows
    from both feature classes are preserved. Any rows that have
    unmatched values from the two feature classes are assigned null
    values.]{#d131900 .expandinginline style="display:none"} .

10. Accept the default query name in the **Query name** text box, or
    enter a new name to which the join will be saved.

11. Assign an optional description for the query.

12. To display the new join in a map window, click the **Display join in
    map window** check box to enable the option.

13. Accept the default map window name or enter another name.

14. Click **Style** to change the default display style.

15. To display the new join in a data window, click the **Display join
    in data window** check box.

16. Accept the default data window name or enter another name.

17. Click **OK** to generate, and, if specified, display the new join.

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
