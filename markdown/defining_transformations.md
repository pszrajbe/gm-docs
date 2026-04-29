#### Defining Transformations {#t342883 .heading4}

Transformations are an optional means to filter and/or alter the input
feature data before it is output to the target. Any number of
transformations of different types can be added for a given feature set,
and the transformations can be applied in any order.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You must take care that the order
of the transformations specified returns the desired results.  For
example, applying a functional attribute transformation creates a new
field.  This field is then available for later transformations, but not
earlier ones.

To improve performance, filtering should be applied as early as
possible.  Schema Remodeler attempts to combine filters (both attribute
and spatial) when possible and applies them at the database level in
order to minimize the amount of data that needs to be served.  Only
filters at the start of the transformation pipeline are considered by
Schema Remodeler in this process.  Filtering early reduces the amount of
data that is passed through later transformations, resulting in fewer
computations and better performance.

### Before You Begin {#before-you-begin .heading3}

This procedure assumes that you have already completed the following
steps:

1.  Start the Schema Remodeler utility by selecting **GeoMedia Desktop
    2023 \> \> Schema Remodeler** from **Start** menu.  The [Schema
    Remodeler dialog
    box](schema_remodeler_dialog_box.htm "Schema Remodeler Dialog"){#h342974
    .jumptemplate target="_self"} displays.
2.  Create or open a transformation warehouse.
3.  Enter the necessary information in the **Source** (and, optionally,
    the **Target** tab, although the target information can be defined
    after the transformations are defined).
4.  On the **Feature Set** tab, define the source connection and source
    feature class for the feature set you are defining.
5.  Use the procedure below to define one or more transformations.

### Procedure {#procedure .heading3}

1.  Click in the **Transformations** cell for the feature set you are
    defining on the **Feature Sets** tab of the **Schema Remodeler**
    dialog box.

    *The* [Transformations dialog
    box](transform_before_and_after.htm "Transformations Dialog Box"){#h343062
    .jumptemplate target="_self"} is displayed.

    ![](o343058.png){#f343058 .hgdalloutputslinkedgeomediatemplate
    height="192" width="500" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  To add a transformation, click **Add** and select the type of
    transformation that you want from the list that displays.

    *The transformation is added to the Transformations field, and
    details of the particular type of transformation that you added are
    displayed in the* **Transformation details** *frame*.

3.  Select the transformation type from the following list for more
    information on each type:
      ----------------------------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------
      [Attribute filter](transform_attribute_filter.htm "Attribute Filter Transformation"){#h343063 .jumptemplate target="_self"}   [Custom Transform](transform_custom.htm "Custom Transformation"){#h343064 .jumptemplate target="_self"}                             [Functional Attributes](transform_functional_attribute.htm "Functional Attribute Transformation"){#h343065 .jumptemplate target="_self"}
      [Sequence](transform_sequence.htm "Sequence Transformation"){#h343066 .jumptemplate target="_self"}                           [Spatial Difference](transform_spatial_difference.htm "Spatial Difference Transformation"){#h343067 .jumptemplate target="_self"}   [Spatial Intersection](transform_spatial_intersection.htm "Spatial Intersection Transformation"){#h343068 .jumptemplate target="_self"}
      [Spatial Query](transform_spatial_query.htm "Spatial Query Transformation"){#h343069 .jumptemplate target="_self"}            [Spatial Filter](transform_spatial_filter.htm "Spatial Filter Transformation"){#h343070 .jumptemplate target="_self"}               [Temporal Filter](transform_temporal_filter.htm "Temporal Filter Transformation"){#h343071 .jumptemplate target="_self"}
      [Analytical Merge](transform_analytical_merge.htm "Analytical Merge Transformation"){#h343072 .jumptemplate target="_self"}                                                                                                                                        
      ----------------------------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------

4.  When a transformation requires a field name, the **Available
    fields** list shows which fields are currently available for that
    transformation. You can double click on the desired attribute in the
    **Available fields** list to specify the attribute name in this
    dialog box.

5.  You can validate the transformation that you have defined to insure
    the parameters that you specified are correct by selecting the
    **Validate** button.

6.  Click **OK** on the **Transformations** dialog box.

7.  Select **File \> Save Transformation Warehouse** to save the changes
    to the transformation warehouse.
