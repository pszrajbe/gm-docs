##### Updating Attributes in GeoMedia Professional and GeoMedia Advantage {#t131027 .heading5}

Use **Vector \> Attributes \> Update \> Update Attributes** in GeoMedia
Professional/**Vector \> Attributes \> Update Attributes** in GeoMedia
Advantage to update the attribute values for multiple features within a
feature class automatically rather than one at a time. This command lets
you update the attributes in several ways:

- Typing a constant value (such as 5 or 'Smith') or a combination of
  values into the **Value** field(s) of the **Update Attributes** dialog
  box.
- Typing a simple mathematical expression into the **Value** field of
  the dialog box.
- Right clicking in any **Value** field to open a right-click menu with
  the options **Length**, **Area**, and **Perimeter**, then selecting
  one of these to append the corresponding fully qualified expression
  (the optional arguments in these cases are provided) to the value
  string.
- Creating a functional attribute expression in the **Expression**
  dialog box, accessed through **Update Attributes**.

This command can be used on a feature class, category, reference
feature, query, or a select set. Before using this command, you must
have a connection open to a read-write warehouse.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When entering constants for
columns with a data type \"date\" assigned, you must enter the
information in the form \"Date(yyyy,mm,dd)\".  For Boolean fields, you
must enter 0 for False and 1 for True or use one of the logical
functions from the **Expression** dialog box.

To Update Attributes

1.  Select **Vector \> Attributes \> Update \> Update Attributes** or
    **Vector \> Attributes \> Update Attributes**.

2.  On the **[Update
    Attributes](update_attributes_dialog_box.htm "Update Attributes Dialog Box"){#h131028
    .jumptemplate target="_self"}** dialog box, select a feature class,
    category, reference feature, query, or select set object from the
    **Update features in** field.

3.  Select one or more attributes from the **Attributes to update**
    list; then type the update value(s) and/or expression(s) into the
    corresponding **Value** field(s), or use the right-click menu.

    -AND/OR-

    Right click for standard functions to calculate area, length, or
    perimeter.

    -AND/OR-

    Select one or more attributes from the **Attributes to update**
    list; then click **Expression** or double click the attribute field
    to open the
    **[Expression](functional_attribute_dialog_box.htm "Functional Attribute Dialog"){#h131008
    .jumptemplate target="_self"}** dialog box.

4.  On the **Expression for \<attribute name\>** dialog box, create the
    expression for the selected attribute.

5.  Click **OK** to write the expression back to the selected attribute
    field.

6.  *Optional*:  Uncheck the **Enable undo and logging** check box.
     Undo will NOT be available after features are updated when this
    option is unchecked.

7.  After forming expressions and/or entering values for all the
    features to be updated, click **Apply** to compute and update the
    values. 

8.  *Optional*:  Press ESC to stop updates.

### Warning - Interdependent Calculations {#warning---interdependent-calculations .heading3}

The attributes are sorted, displayed, and evaluated alphabetically.  For
example, ParcelArea would be evaluated before ParcelCost.  If ParcelArea
is updated using the Functional Attribute Area expression and ParcelCost
is to be updated based on the value of the ParcelArea expression, the
update can be accomplished in one operation.  The correct values for
both attributes will be inserted in one update.

However, if the ParcelArea attribute were named ParcelSquareMeters
instead, the updated value for ParcelCost would not be correct if you
perform the update in a single operation.  An incorrect value may be
returned because ParcelCost is dependent upon ParcelSquareMeters, but
ParcelCost is evaluated first.  To obtain the correct updated values in
this example, you would need to update ParcelSquareMeters first, and
then update ParcelCost in a subsequent Update Attributes operation, or
use the scope identifier "Input" or \"Output" preceding attributes to
form expressions (easily through the **Functional Attributes** Dialog).

### Invalid Readouts {#invalid-readouts .heading3}

Errors encountered (due to division by zero, creation of duplicate
values in the index, primary key, or relationship, network problems, and
so forth) while updating the database with a specified value will be
logged in the error file.  The log file will be created in the user
**warehouse** folder with the root name being the same as the feature
class name and **.txt** extension.  A message box will be displayed at
the end if any error was encountered during any run of the command.

### Invalid Syntax {#invalid-syntax .heading3}

You may receive an error message if you have entered invalid syntax,
such as a misspelled attribute name or missing parenthesis.

### Ambiguous Expressions {#ambiguous-expressions .heading3}

When an ambiguous expression has been entered, the command is unable to
evaluate it. In such cases, attribute references in the expression refer
to the expression's result, creating a circular reference. For example,
you enter the following expression:

POP=MALEPOP+FEMALEPOP

And then you type

MALEPOP=POP-FEMALEPOP

Both expressions are correct, but to calculate the first expression, you
need the male population from the second expression, which in turn needs
the value of the total population from the first expression. Such
expressions are ambiguous, because the order in which the expressions
are to be calculated cannot be determined.  You may use the scope
identifier "Input" or "Output" preceding attributes to resolve ambiguity
in this case.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- For selected features there is an additional node in the treeview
  named **Select Set**. For each feature class having an instance in the
  select set, there is a leaf node in the treeview named *\<feature
  class name\>* under the leaf node *\<connection name\>* that is a leaf
  node of **Select Set**.
- Character values must be enclosed in single quotes.
- Holding the pointer over an attribute name on the **Update
  Attributes** dialog box displays its data type.

+-------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                      |
|                                                                               |
| [Editing Feature Geometry](131580.htm){target="_self"}                        |
|                                                                               |
| [Using Construction Aids in GeoMedia Professional and GeoMedia                |
| Advantage](using_construction_aids.htm){target="_self"}                       |
|                                                                               |
| [Changing a Feature Class in GeoMedia                                         |
| Professional](changing_a_feature_class.htm){target="_self"}                   |
|                                                                               |
| [Adding and Continuing Feature Geometry in GeoMedia                           |
| Professional](adding_and_continuing_feature_gmp.htm){target="_self"}          |
|                                                                               |
| [Updating Attributes Using Text in GeoMedia                                   |
| Professional](updating_attributes_using_text.htm){target="_self"}             |
|                                                                               |
| [Copying Attribute Definitions in GeoMedia                                    |
| Professional](copying_attribute_definitions.htm){target="_self"}              |
|                                                                               |
| [Copying Attributes in GeoMedia                                               |
| Professional](copying_attributes.htm){target="_self"}                         |
|                                                                               |
| [Working with Feature, Image, and Select Set                                  |
| Properties](editing_and_reviewing_feature_im.htm){target="_self"}             |
|                                                                               |
| [Editing Feature Geometry](editing_feature_geometry_gmp.htm){target="_self"}  |
|                                                                               |
| [Generating Base Geometry](generating_base_geometry.htm){target="_self"}      |
|                                                                               |
| [Simplifying Geometry in GeoMedia Professional and GeoMedia                   |
| Advantage](216232.htm){target="_self"}                                        |
|                                                                               |
| [Smoothing Geometry in GeoMedia Professional and GeoMedia                     |
| Advantage](216263.htm){target="_self"}                                        |
|                                                                               |
| [Moving Feature Geometry, Images, or Labels in GeoMedia Professional and      |
| GeoMedia Advantage](moving_feature_geometry_images_o.htm){target="_self"}     |
|                                                                               |
| [Deleting Feature                                                             |
| Geometry](deleting_feature_geometry_gmp.htm){target="_self"}                  |
|                                                                               |
| [Partially Deleting a Linear Feature in GeoMedia                              |
| Professional](partially_deleting_a_linear_feature.htm){target="_self"}        |
|                                                                               |
| [Splitting Features in GeoMedia Professional and GeoMedia                     |
| Advantage](splitting_features.htm){target="_self"}                            |
|                                                                               |
| [Merging Features in GeoMedia Professional and GeoMedia                       |
| Advantage](merging_features.htm){target="_self"}                              |
|                                                                               |
| [Copying Features in GeoMedia Professional and GeoMedia                       |
| Advantage](copying_features.htm){target="_self"}                              |
|                                                                               |
| [Copying a Feature Parallel in GeoMedia                                       |
| Professional](copying_a_feature_parallel.htm){target="_self"}                 |
|                                                                               |
| [Spinning Geometry](spinning_geometry_gmp.htm){target="_self"}                |
|                                                                               |
| [Trimming Linear Features in GeoMedia                                         |
| Professional](trimming_linear_features_dynamic.htm){target="_self"}           |
|                                                                               |
| [Trimming a Linear Feature to Intersection in GeoMedia                        |
| Professional](trimming_a_linear_feature.htm){target="_self"}                  |
|                                                                               |
| [Extending a Linear Feature in GeoMedia                                       |
| Professional](extending_a_linear_feature_dynamic.htm){target="_self"}         |
|                                                                               |
| [Extending a Linear Feature to an Intersection in GeoMedia                    |
| Professional](extending_a_linear_feature.htm){target="_self"}                 |
|                                                                               |
| [Extending Two Lines to Intersection in GeoMedia                              |
| Professional](extending_two_lines_to_intersection.htm){target="_self"}        |
|                                                                               |
| [Constructing a Circular Fillet in GeoMedia                                   |
| Professional](constructing_a_circular_fillet.htm){target="_self"}             |
|                                                                               |
| [Rotating Features in GeoMedia                                                |
| Professional](rotating_features_in_geomedia_professional.htm){target="_self"} |
|                                                                               |
| [Reversing Direction in GeoMedia                                              |
| Professional](reversing_direction.htm){target="_self"}                        |
|                                                                               |
| [Redigitizing Geometry in GeoMedia Professional and GeoMedia                  |
| Advantage](redigitizing_geometry.htm){target="_self"}                         |
|                                                                               |
| [Inserting an Intersection in GeoMedia                                        |
| Professional](inserting_an_intersection.htm){target="_self"}                  |
|                                                                               |
| [Deleting Features](deleting_features_gmp.htm){target="_self"}                |
|                                                                               |
| [Undoing Placement and Editing Modifications in GeoMedia Professional and     |
| GeoMedia Advantage](undoing_placement_and_editing_mo_1.htm){target="_self"}   |
|                                                                               |
| [Redoing Placement and Editing Modifications in GeoMedia Professional and     |
| GeoMedia Advantage](redoing_placement_and_editing_mo.htm){target="_self"}     |
|                                                                               |
| [Setting the Default Height in GeoMedia                                       |
| Professional](setting_the_default_height.htm){target="_self"}                 |
+-------------------------------------------------------------------------------+
