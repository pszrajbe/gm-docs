#### Defining Query Filters {#t131878 .heading4}

After you select a [feature
class](javascript:toggleInline('130930') "feature class"){#h130930
.expandinginlinetemplate target="_self"}[ The classification to which
each instance of a feature is assigned. For example, a data set
generally consists of several feature classes, such as roads, bridges,
schools, and churches.]{#d130930 .expandinginline style="display:none"}
or a [query](javascript:toggleInline('130884') "query"){#h130884
.expandinginlinetemplate target="_self"}[ To request information from a
database; also the request itself. You run queries on feature classes
and on other queries. You can define both attribute filter and spatial
queries. Labels and joins can also be stored as queries.]{#d130884
.expandinginline style="display:none"} to use to define a new query, you
can select **Filter** from the query dialog box to construct a query
filter. Constructing a query filter allows you to restrict the
information you want in the query results.

1.  On the **[Attribute
    Query](attribute_query_dialog_box.htm "Attribute Query Dialog Box"){#h131693
    .jumptemplate target="_self"}** or **[Spatial
    Query](spatial_query_dialog_box.htm "Spatial Query Dialog Box"){#h131879
    .jumptemplate target="_self"}** dialog box, click **Filter** to open
    the **[Filter](filter_dialog_box_gmp.htm "Filter Dialog"){#h131695
    .jumptemplate target="_self"}** dialog box.

2.  From the **Attribute** box, select the
    [attribute](javascript:toggleInline('130934') "attribute"){#h130934
    .expandinginlinetemplate target="_self"}[ A column or field in a
    database table; nongraphic information stored in a table and linked
    to a feature.]{#d130934 .expandinginline style="display:none"} you
    want to use for the query, and click the down arrow button.

3.  From the **Operators** section, select the operator you want to use
    for the query. The button operators are the same for all warehouses.
    The operators that you access from the drop-down list vary depending
    on the type of warehouse
    [connection](javascript:toggleInline('130801') "connection"){#h130801
    .expandinginlinetemplate target="_self"}[ The link between a
    GeoWorkspace and a warehouse.]{#d130801 .expandinginline
    style="display:none"} .

4.  Type a value in the text box below the **Show values** button, or
    click the **Show values** button to display the list of valid values
    for the selected attribute.

    A message might appear to notify you that processing may take longer
    for large datasets. (The appearance of this message box depends on
    the options you have selected from the **General** tab of the
    **[Options](options_dialog_box.htm "Options Dialog Box"){#h130886
    .jumptemplate target="_self"}** dialog box.)

5.  When the list of values appears, select a value from the list, and
    click the down arrow button.

6.  Click **OK** on the **Filter** dialog box.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The different types of connections
that you can query often vary in the specific dialect of SQL that they
understand. The **Filter** dialog box understands the SQL dialect of
each connection type delivered with the software and formats the SQL
that it generates accordingly. For date/time queries in particular, and
possibly other situations as well, you must directly edit the SQL text
in the **Filter** textbox to successfully issue a query.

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
