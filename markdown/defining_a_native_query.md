#### Defining a Native Query {#t131884 .heading4}

**Native Query** is a flexible command that allows the client
application to perform a native, server-based query that is exposed by
the server. This functionality may range from performing a query that
requests information from the database about two feature classes to
queries based on their spatial relationship with each other on an Oracle
data server. This command allows you to use the particular strengths of
the data server to improve data retrieval and perform special
capabilities that are only available in the server.

**Native Query** takes as input a server connection to a warehouse that
supports native-query capability and server specific parameters (spatial
and attribute query operators) used to define the native query.

For the Oracle data server, the input includes:

- The target spatial feature class with an optionally defined attribute
  filter
- A spatial query consisting of a spatial operator
- A criteria spatial feature class from the input connection with an
  optionally defined attribute filter

To Define an Oracle Native Query

When working with a connection to an Oracle database (with Spatial
Cartridge), **Native Query** allows you to select the target feature
class, an Oracle Spatial Cartridge spatial operator, and the criteria
feature class. The query is executed on the Oracle database, taking
advantage of the Spatial Cartridge query engine.

1.  Select **Analysis \> Attribute \> Native Query**.
2.  Select the Oracle connection from the **Connection** drop-down list
    on the **[Native
    Query](native_query_dialog_box.htm "Native Query Dialog Box"){#h131726
    .jumptemplate target="_self"}** dialog box.
3.  From the **Select features in** drop-down list, select the target
    feature class for which the query is to generate results.
4.  *Optional:* Click **Filter** to define an attribute filter for the
    selected feature class using the
    **[Filter](filter_dialog_box_gmp.htm "Filter Dialog"){#h131695
    .jumptemplate target="_self"}** dialog box.
5.  Select one or more spatial operators from the **That** drop-down
    list. For more information on the Oracle spatial operators, see
    [Spatial Operators for Oracle Native
    Query](spatial_operators_for_oracle_nat.htm "Spatial Operators for Oracle Native Query"){#h131732
    .jumptemplate target="_self"}.
6.  Select the appropriate criteria feature class from the **Features
    in** drop-down list.
7.  *Optional:* Click **Filter** to define an attribute filter for the
    selected constraining feature class using the **Filter** dialog box.
8.  Accept the default query name, or type an appropriate name in the
    **Query name** field.
9.  *Optional:* Enter a query description.
10. Verify the default option to display the results in a map window, or
    click the **Display query in map window** option to remove the
    checkmark and to **not** display the results in a map window.
11. If you display the results in a map window, accept the active map
    window, select another existing map window, or enter a new map
    window name.
12. *Optional:* Click **Style** to override the default display style
    for the results using the **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
    .jumptemplate target="_self"}** dialog box; then click **OK**.
13. Verify the default option to display the results in a data window,
    or click the **Display query in data window** option to remove the
    checkmark and to **not** display the results in a data window.
14. If you display the results in a data window, accept the active data
    window, select another existing data window, or enter a new data
    window name.
15. Click **OK** to generate and to display the native query results.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- If you do not select either a map window or a data window, the query
  is only appended to the query folder. It can then be displayed at any
  time.
- The spatial operators used by **Native Query** are specific to Oracle
  Spatial Cartridge and are different from those used by the **Spatial
  Query** command.
- Because of the intensive nature of some queries, membership changes
  are not automatically reflected in an existing query. The user must
  refresh the query to handle such changes. However, value changes in
  existing membership are notified to all existing queries in the client
  application and are updated automatically.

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
