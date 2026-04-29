###### Feature Sets Tab (Export to file) {#t342927 .heading6}

This tab lets you define a *feature set*, which specifies the data that
is pulled from the input data source, how it is filtered and
transformed, and how it is mapped to the output.  You must define at
least one feature set before you execute Schema Remodeler. Whether
outputting to a read-write GDO warehouse or exporting to a file,
defining a feature set involves specifying a unique name, an input
feature class, optional transformations, and whether or not the feature
set is currently active.

This tab displays the **Target export to file** grid if you selected
**Export to file** on the **Target** tab.

### Tab Options {#tab-options .heading3}

**Target export to file**

You can delete an existing feature set by selecting the row and by
pressing DELETE.  New rows are added automatically after the **Source
Feature Class** is defined for the current last row.

**Check box**

If checked, the feature set is selected for processing when Schema
Remodeler is executed.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If you execute Schema Remodeler
from the command line and you use the \[ActiveFeatureSets\] setting to
specify which feature sets you want to be active, that setting is used
and this check box is ignored.  However, if you do not specify the
\[ActiveFeatureSets\] setting on the command line, this check box is
used.

**Feature Set Name**

A user-specified unique name for the feature set.  The default name is
*NewFeatureSet* with a unique number appended if necessary.

**Source Connection**

When clicked, a drop-down list displays that lets you select the source
connection for the feature set.  If no source connection is specified,
*(none)* is displayed.

**Source Feature Class**

When clicked, a drop-down list displays that lets you select an input
feature class from the list of available feature classes in the selected
**Source Connection**.  The list is empty if no source connection is
specified.  If no source feature class is specified, (none) is
displayed.

**Transformations**

When clicked, a cell button displays.  Click the button to display the
**[Transformations](transform_before_and_after.htm "Transformations Dialog Box"){#h343062
.jumptemplate target="_self"}** [dialog
box](transform_before_and_after.htm "Transformations Dialog Box"){#h343062_2
.jumptemplate target="_self"}.  If one or more transformations are
defined, this cell displays Transformed.  If no transformations are
defined, (none) is displayed.

**Export Parameters**

Parameters that are specified based on the export format you selected on
the **Target** tab of the **Schema Remodeler** dialog box.  When
clicked, a cell button displays.  Click the button to display the
[export
parameters](export_parameters.htm "Export Parameters Dialog Boxes"){#h343052
.jumptemplate target="_self"} for the specific format that you selected
in the **Export format** field on the **Target** tab of the **Schema
Remodeler** dialog box.  When the export parameters are successfully
defined, this cell displays Set.  If no export parameters are defined,
this cell displays Not **Set**.

**Attribute Mapping**

When clicked, a cell button displays.  Click the button to display the
**[Define Output
Fields](define_output_fields_dialog_box.htm "Define Output Fields Dialog Box"){#h343057
.jumptemplate target="_self"}** [dialog
box](define_output_fields_dialog_box.htm "Define Output Fields Dialog Box"){#h343057_2
.jumptemplate target="_self"} to specify which fields are to be
exported.  If at least one field is mapped, this cell displays
**Mapped**.  If fields are not mapped, this cell displays **Not
Mapped**.

**Tileset**

When clicked, a drop-down list displays that lets you select a tileset
from a list of defined tilesets.  If a tilesets is selected, this cell
displays the tileset name.  If a tileset is not selected, *(none)* is
displayed.

**Select All**

Lets you select all of the defined feature sets as active.  Active
feature sets are processed when Schema Remodeler is executed.

**Unselect All**

Lets you unselect all of the defined feature sets, making them inactive.
 Only active feature sets are processed when Schema Remodeler is
executed.
