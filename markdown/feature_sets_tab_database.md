###### Feature Sets Tab (Output to database) {#t342926 .heading6}

This tab lets you define a *feature set*, which specifies the data that
is pulled from the input data source, how it is filtered and
transformed, and how it is mapped to the output.  You must define at
least one feature set before you execute Schema Remodeler. Whether
outputting to a read-write GDO warehouse or exporting to a file,
defining a feature set involves specifying a unique name, an input
feature class, optional transformations, and whether or not the feature
set is currently active.

This tab displays the **Target output to database** grid if you selected
**Output to database** on the **Target** tab.

### Tab Options {#tab-options .heading3}

**Target output to database**

Displays the feature sets in the order in which they were defined, and
the feature sets cannot be reordered.  You can delete an existing
feature set by selecting the row and by pressing the **Delete** button
or the DELETE key.  New rows are added automatically after the **Source
Feature Class** is defined for the current last row.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}  If the defined source is not
connected or the defined source feature does not exist, the row is
grayed out, and the **Transformations** and **Attribute Mapping** values
cannot be accessed.  If the defined source feature does not exist, the
**Transformations** column of the row displays (disabled).  In these
cases, the feature set is not processed when executed, and the log file
records that the feature set is not processed since its source feature
does not exist.  The active checkbox setting does not change, but the
whole row cannot be accessed or changed.

**Check box**

If checked, the feature set is selected for processing when Schema
Remodeler is executed.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If you execute Schema Remodeler
from the command line and you use the \[ActiveFeatureSets\] setting to
specify which feature sets you want to be active, that setting is used
and this check box is ignored.  However, if you do not specify the
\[ActiveFeatureSets\] setting on the command line, this check box is
used.

**Feature Set Name**

A unique name for the feature set that you can specify.  The default
name is *NewFeatureSet* with a unique number appended if necessary.

**Source Connection**

When clicked, a drop-down list displays that lets you select the source
connection for the feature set.  If no source connection is specified,
*(none)* is displayed.

**Source Feature Class**

When clicked, a drop-down list displays that lets you select an input
feature class from the list of available feature classes in the selected
Source Connection.  The list is empty if no source connection is
specified.  If no source feature class is specified, (none) is
displayed.

**Transformations**

When clicked, a cell button displays.  Click the button to display the
[Transformations dialog
box](transform_before_and_after.htm "Transformations Dialog Box"){#h343062
.jumptemplate target="_self"}.  If one or more transformations are
defined, this cell displays **Transformed.  **If no transformations are
defined, (none) is displayed.

**Target Feature Class**

When clicked, a drop-down list displays that lets you specify the target
feature class.  The list of available target feature classes initially
displays just the target feature classes of the same type as the source
feature class.  The \<Show All\> option lets you expand the list to
display all of the existing tables in the target connection, and the
\<Show Like Features\> option lets you return to the list of target
feature classes of the same type.  The \<Create Like\...\> option lets
you create a new table within the target connection, using the [Create
Table dialog
box](create_table_dialog_box.htm "Create Table Dialog Box"){#h343010
.jumptemplate target="_self"}.

**Attribute Mapping**

When clicked, a cell button displays.  Click the button to display the
[Attribute Mapping dialog
box](attribute_mapping_dialog_box.htm "Attribute Mapping Dialog Box"){#h343031
.jumptemplate target="_self"}.  If fields are mapped properly, this cell
displays **Mapped**.  If fields are not mapped, this cell displays **Not
Mapped**.

**Select All**

Lets you select all of the defined feature sets as active.  Active
feature sets are processed when Schema Remodeler is executed.

**Unselect All**

Lets you unselect all of the defined feature sets, making them inactive.
 Only active feature sets are processed when Schema Remodeler is
executed.

**Delete**

Lets you delete a feature set by first selecting the row that you want
to delete, and then by pressing this button or by using the DELETE key.

![](o343011.png){#f343011 .hgdalloutputslinkedgeomediatemplate
height="22" width="23" vspace="0" hspace="0" align="bottom" border="0"}
**(Expand)**

Clicking the Expand button displays the [expanded feature set
view](expanded_feature_set_view.htm "Expanded Feature Set View"){#h343020
.jumptemplate target="_self"} that lets you map features in a
side-by-side layout.  Once expanded, the ![](o343012.png){#f343012
.hgdalloutputslinkedgeomediatemplate height="20" width="21" vspace="0"
hspace="0" align="bottom" border="0"} (Collapse) button is displayed so
that you can collapse the expanded view.
