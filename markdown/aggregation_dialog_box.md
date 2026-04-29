## Aggregation Dialog Box {#t131023 .heading2}

Select **[Analysis \> Analytical \>
Aggregation](aggregating_features.htm "Aggregating Features"){#h131014
.jumptemplate target="_self"}** to access this dialog box and to specify
the aggregation criteria, the resolution operator, and the definition of
output functional attributes to be computed from the summary (input)
features and the detail features.

### Dialog Box Options {#dialog-box-options .heading3}

**Aggregate to summary features in**

Select a summary feature class or query from the drop-down list.  You
may select from point, linear, area, compound, and nongraphic feature
classes.

**From detail features in**

Select a detail feature class or query from the drop-down list.  You may
select from point, linear, area, compound, and nongraphic feature
classes.

**Spatial Aggregation Tab**

Specify a spatial operator for spatially based aggregation if the
summary and detail feature classes are spatial feature classes.

**Aggregate where summary features**

Select this check box to allow user-defined spatial aggregation.  This
option is enabled when both the summary and detail feature class are
spatial feature classes.

**Spatial operator**

Select a spatial operator from the drop-down list. For more information
on spatial operators, see [Spatial Operators for
Queries](spatial_operators_for_queries.htm "Spatial Operators for Queries"){#h131703
.jumptemplate target="_self"}. The **Accumulate nearest** and **Are
nearest to** operators are specific to aggregation:

**Accumulate nearest** - This operator provides aggregation of the
closest detail feature to each input summary feature. Accumulate nearest
allows you to find the nearest detail feature attribute for each summary
feature. Each summary feature has exactly one detail feature assigned to
it. Some detail features may not get assigned to a summary feature,
while some detail features may be assigned to multiple summary features.

Even though each summary feature has one detail feature because of the
nature of the **Aggregation** command, the FIRST function has to be used
to get the desired nearest attribute(s) from the one detail feature.

**Example:**

Finds the single nearest super market (detail) for each house (summary).

Some examples of expressions that are used in the output functional
attribute when this spatial operator is used:

*FIRST(input.attribute)* can be used to get the attribute from the
nearest detail.

*FORMATMEAS(DISTANCE(Input.Geometry, FIRST(Detail.Geometry)),
FormatType.Distance, Mile, 2)* can be used to get the distance of the
nearest detail in miles with 2 decimal places.

**Are nearest to** - This operator provides aggregation of each detail
to a single nearest input summary feature. Each detail feature is
assigned to exactly one summary feature. Some summary features may not
have any detail feature assigned, while some summary features may have
multiple detail features assigned. When this operator is used, the
Resolution Operator is ignored. The detailed features to be aggregated
are sorted in order from nearest to farthest.

**Example:**

Assign every house (detail) to its nearest super market (summary).

Some examples of expressions that are used in the output functional
attribute when this spatial operator is used:

*COUNT(\*)* can be used to count the number of detail items (customers
for example) that are mapped as the nearest to the summary feature
(stores for example). In other words, the number of detail records the
store serves, as the store is the closest to those particular customers
than any other store.

*CONCATENATE(",",Detail.Customer_Name)* can be used to obtain a
comma-separated list of the nearest customer names to which the store
serves as the closest store.

*FIRST(input.attribute)* can be used to return the attribute of the
nearest customer to which the store serves as the closest store.

Example of a complex expression:

*CONCATENATE(\', \', CAST(Detail.ID,
Text)+\'(\'+FORMATMEAS(DISTANCE(Input.Geometry, Detail.Geometry),
FormatType.Distance, Mile, 2)+\'mi)\')* can be used to get a
comma-separated output such as \"(ID of detail, distance from summary
feature)\" in ascending order of distance: 10(50.55mi), 11(71.57mi).

**Distance**

If you select the **are within distance of** operator, enter the
distance for the query.

**Units**

Enter the units of measure for distance if the **are within distance
of** spatial operator has been selected.

**Attribute Aggregation Tab**

Specify one or more attribute pairs for use in determining if features
should be aggregated based on the equivalence of attribute values.

**Summary attributes**

Select a summary attribute from the list of all displayable attributes.
 This field is enabled only when an input feature class or query has
been selected.  At least one attribute should be selected.

**Detail attributes**

Select a detail attribute from the list of all displayable attributes.
 This field is enabled only when an input feature class or query has
been selected.  At least one attribute should be selected.

**Selected attribute pairs**

Displays the names of the selected attribute pairs.  This field is
enabled when a summary and detail feature class or query has been
selected.

**Output Tab**

Specify the output definition, which consists of an optional resolution
operator and at least one functional attribute.

**Resolution operator**

Select an operator to be used to indicate how to resolve the ambiguous
case in which a detail feature can be aggregated to more than one
summary feature.

**Output functional attributes**

Specify output functional attributes.  At least one functional attribute
must be defined.

![](17665.gif){#f17665 .alialloutputsgraphic height="14" width="35"
vspace="0" hspace="0" align="bottom" border="0"} In defining a
functional attribute, you can use the buttons to the right of the
**Output functional attributes** field or the [Functional Attributes
right-click
menu](functional_attributes_right_mouse_menu.htm "Functional Attributes Right-Click Menu"){#h131020
.jumptemplate target="_self"}.  The menu contains shortcuts for creating
common functional attribute definitions.

**New**

Select to open the [Functional
Attribute](functional_attribute_dialog_box.htm "Functional Attribute Dialog"){#h131008
.jumptemplate target="_self"} dialog box for creating new functional
attributes.

**Properties**

Select to open the **Functional Attribute** dialog box for reviewing or
editing functional attributes.

**Delete**

Select to delete the selected functional attributes.

**Output aggregation as query**

Allows you to store the results of the aggregation by creating a new
query or appending to an existing query.

**Query name**

Accept the default query name, or enter a new name.

**Description**

Enter a description for the new query, or edit an existing description.
 (Optional)

**Display aggregation in map window**

Select to display the results of the merge in a map window.

**Map window name**

Accept the existing map window, or enter a new map window name.

**Style**

Select to open the [Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"} dialog box and to specify a new display
style for the merge results.

**Display aggregation in data window**

Select to display the results in a data window.

**Data window name**

Accept the existing data window, or enter a new data window name.
