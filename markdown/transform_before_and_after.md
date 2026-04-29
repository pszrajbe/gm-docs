##### Transformations Dialog Box {#t342891 .heading5}

The **Transformations** dialog box displays when the **Transformation**
cell button is selected from the **Feature Sets** tab of the **Schema
Remodeler** dialog box.

Transformations are optional means to filter and/or alter the input
feature data before it is output to the target.  Multiple
transformations can be applied in any order.

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
You must take care that the order of the transformations specified
returns the desired results.  For example, applying a functional
attribute transformation creates a new field.  This field is then
available for later transformations, but not earlier ones.

To improve performance, filtering should be applied as early as
possible.  Schema Remodeler attempts to combine filters (both attribute
and spatial) when possible and applies them at the database level in
order to minimize the amount of data that needs to be served.  Only
filters at the start of the transformation pipeline are considered by
Schema Remodeler in this process.  Filtering early reduces the amount of
data that is passed through later transformations, resulting in fewer
computations and better performance.

### Dialog Box Options {#dialog-box-options .heading3}

**Transformations**

The Transformation field shows the user-defined transformations in the
order they will be applied.  You can change the order in which the
transformations are applied by selecting a transformation in the
transformation list box, and by clicking the up or down arrow to change
its relative position.

You can add a new transformation by selecting the **Add** button.  You
can delete a transformation by selecting it in the **Transformations**
field and then by selecting the **Remove** button.

To review the details of a transformation, select it in the
transformation list box and the details are displayed in the
**Transformation Details** field in the center of the form.

**Add**

Displays a list of available transformations.   Add a new transformation
by selecting the type of transformation that you want from the list.
 Details of the particular type of transformation that you added are
displayed in the **Transformation Details** frame so that necessary
parameters for the new transformation can be defined.

**Remove**

Lets you remove a transformation.  Select the transformation to be
removed, and then select **Remove**.

**Move First**

Lets you reorder the transformations by moving the selected
transformation to the top of the list.

**Move Up**

Lets you reorder the transformations by moving the selected
transformation up one position in the list.

**Move Down**

Lets you reorder the transformations by moving the selected
transformation down one position in the list.

**Move Last**

Lets you reorder the transformations by moving the selected
transformation to the bottom of the list.

**Transformation details**

When you select **Add** or an existing transformation, additional
options for that transformation are displayed in the **Transformation
details** field.  This fields lets you define the specific parameters
required for that type transformation.

Select the transformation type from the following list for more
information on each type:

  ----------------------------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------
  [Attribute filter](transform_attribute_filter.htm "Attribute Filter Transformation"){#h343063 .jumptemplate target="_self"}   [Custom Transform](transform_custom.htm "Custom Transformation"){#h343064 .jumptemplate target="_self"}                             [Functional Attributes](transform_functional_attribute.htm "Functional Attribute Transformation"){#h343065 .jumptemplate target="_self"}
  [Sequence](transform_sequence.htm "Sequence Transformation"){#h343066 .jumptemplate target="_self"}                           [Spatial Difference](transform_spatial_difference.htm "Spatial Difference Transformation"){#h343067 .jumptemplate target="_self"}   [Spatial Intersection](transform_spatial_intersection.htm "Spatial Intersection Transformation"){#h343068 .jumptemplate target="_self"}
  [Spatial Query](transform_spatial_query.htm "Spatial Query Transformation"){#h343069 .jumptemplate target="_self"}            [Spatial Filter](transform_spatial_filter.htm "Spatial Filter Transformation"){#h343070 .jumptemplate target="_self"}               [Temporal Filter](transform_temporal_filter.htm "Temporal Filter Transformation"){#h343071 .jumptemplate target="_self"}
  [Analytical Merge](transform_analytical_merge.htm "Analytical Merge Transformation"){#h343072 .jumptemplate target="_self"}                                                                                                                                        
  ----------------------------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------

**Validate**

You can validate the transformation that you have defined to insure the
parameters that you specified are correct by selecting the **Validate**
button.

**Available fields**

When a transformation requires a field name, the **Available fields**
list shows which fields are currently available for that transformation.
You can double click on the desired attribute in the **Available
fields** list to specify the attribute name in this dialog box. Any
number of transformations of different types can be added for a given
feature set.

**OK**

Saves additions or edits to the transformations in memory and dismisses
the **Transformations** dialog box.  You must select **File \> Save
Transformation Warehouse** to save the changes in the transformation
warehouse.

**Cancel**

Dismisses the **Transformations** dialog box without saving any changes.
