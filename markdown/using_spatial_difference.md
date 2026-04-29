#### Using Spatial Difference {#t131902 .heading4}

Use **Spatial Difference** to perform spatial masking; that is, to
perform a difference operation using the **touch** operator on two sets
of area features to produce resultant geometries.  One feature is
subtracted out of another.  In each case, the feature being subtracted
must be of equal or higher order (area being the highest and point being
the lowest) than the feature from which the subtraction is done (area \>
line \> point).  The following cases are valid input:

From Feature -- Subtract Feature =\> Result

Area -- area =\> area or nothing

Line -- area =\> line or nothing

Line -- line =\> line or nothing

Point -- area =\> point or nothing

Point -- line =\> point or nothing

Point -- point =\> point or nothing

The following cases will not be allowed as input:

From Feature -- Subtract Feature

Area -- line

Area -- point

Line -- point

For the valid input cases, if the intersection formed would cause a
lower order geometric element to be subtracted from a higher order
element, then no subtraction will take place.  For example, if line1 and
line2 intersect only at a single point, then no subtraction can be
performed.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}The *touch* operator returns
features that touch the defined feature in any way -- meeting
overlapping, containing, or being contained by.

1.  Select **Analysis \> Spatial \> Spatial Difference**.

2.  On the **[Spatial
    Difference](spatial_difference_dialog_box.htm "Spatial Difference Dialog Box"){#h131722
    .jumptemplate target="_self"}** dialog box, select the feature class
    to be masked from the **From features in** drop-down list.

3.  *Optional*: Click **Filter** to define an attribute filter for the
    selected feature class on the **Attribute Query** dialog box.

4.  Select the feature class to be used as a mask from the **Subtract
    features in** drop-down list.

5.  *Optional*:  Click **Filter** to define an attribute filter for the
    selected feature class on the **Attribute Query** dialog box.

6.  *Optional*: Change the default query name in the **Query name**
    field, and enter a query description in the **Description** field.

7.  To display the new spatial difference in a map window, verify that
    the **Display difference in map window** check box is selected.

8.  If appropriate, in the **Map window name** field, change the default
    active map window in which to display the spatial difference.

9.  *Optional*: Click **Style**, and change the display style using the
    **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
    .jumptemplate target="_self"}** dialog box.

10. To display the nongraphic attributes of the new spatial difference,
    verify that the **Display difference in data window** check box is
    checked.

11. If appropriate, in the **Data window name** field, change the
    default new data window in which to display the new spatial
    difference.

12. Click **OK**.

    The new spatial difference is generated and displayed in the
    specified map window and/or data window.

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
| [Selecting Attributes](selecting_attributes.htm){target="_self"}      |
|                                                                       |
| [Combining                                                            |
| Features](combining_feature_classes_queries.htm){target="_self"}      |
+-----------------------------------------------------------------------+
