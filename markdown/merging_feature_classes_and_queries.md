#### Merging Feature Classes and Queries {#t131017 .heading4}

**Analytical Merge** lets you dynamically merge features from a feature
class or query as well as aggregate attributes for those features into a
single output feature. This output merge is a query that combines
information from one specific feature class.  The output query is stored
in the GeoWorkspace and can be displayed in the map and/or data window.
 In the merge process, you specify the merge criteria and the output
functional attribute(s) to be computed from the input features. You can
merge all types of feature classes except graphics text or image. The
merge criteria can be attribute based, spatially based, or both.

You can use **Analytical Merge** to operate on both input and output
attributes.  The fields from the input record set are prefixed by INPUT.
 When you create a functional attribute, the new attribute is prefixed
by OUTPUT.  This allows you to perform analytical operations on
previously defined functional attributes with the same operation.  For
example, you can specify the following expressions in one **Analytical
Merge** command:  

MergeGeometry = MERGE(Input Geometry)

AreaOfMergedGeometry = AREA(Output MergeGeometry)

SumOfAreas = SUM(AREA(Input Geometry) )

 \
The last two lines give you the same results if the geometries are only
touching (not overlapping).  If you have overlapped areas, you will get
different results, and in this case the SumOfAreas will be greater than
AreaOfMergedGeometry.

You must define at least one output functional attribute.  For all input
features except nongraphic, the default attribute name is **Geometry**
with the expression \"MERGE(\<Geometry\>)\", where \<Geometry\> is the
name of the primary geometry field of the input feature class or query.
 If the input features are nongraphic, no attribute name is displayed.
 You can also define additional output functional attributes, edit
and/or review attribute properties, and delete functional attributes
through the **Functional Attribute** dialog box.

1.  Select **Analysis \> Analytical \> Analytical Merge**.

2.  On the **[Analytical
    Merge](analytical_merge_dialog_box.htm "Analytical Merge Dialog Box"){#h131018
    .jumptemplate target="_self"}** dialog box, select the feature class
    or query to merge from the **Merge features in** drop-down list.

3.  Select the appropriate **Merge Criteria** option.

4.  If you select **By attribute** or **By attribute and touching**,
    select the appropriate **Attributes** check box(es).

5.  *Optional:*  Click **New** to define additional functional
    attributes on the **Functional Attribute** dialog box.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}In defining a
    functional attribute, you can use the buttons to the right of the
    **Output functional attributes** field or the **[Functional
    Attributes](functional_attributes_right_mouse_menu.htm "Functional Attributes Right-Click Menu"){#h131020
    .jumptemplate target="_self"}** [right-click
    menu](functional_attributes_right_mouse_menu.htm "Functional Attributes Right-Click Menu"){#h131020_2
    .jumptemplate target="_self"}.  The menu contains shortcuts for
    creating common functional attribute definitions.

6.  *Optional:*  Click **Properties** to review and/or edit the
    functional attribute properties on the **Functional Attribute**
    dialog box.

7.  *Optional:*  Click **Delete** to delete the default functional
    attribute.

8.  *Optional:*  Change the default name, and/or type a description of
    the output merge query.

9.  Verify that the **Display merge in map window** box is checked, and
    change in the **Map window name** field, if appropriate, the map
    window in which to display the merge.

    OR

    To not display the merge in a map window, click the **Display merge
    in map window** box to remove the checkmark.

10. *Optional:*  Click Style, and change the default style on the
    **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
    .jumptemplate target="_self"}** dialog box.

11. Verify that the **Display merge in data window** check box is
    selected, and change in the **Data window name** field, if
    appropriate, the data window in which to display the merge.

    OR

    To not display the nongraphic attributes of the merge in a data
    window, select the **Display query in data window** check box to
    remove the checkmark.

12. Click **OK** to generate the merged features.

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
