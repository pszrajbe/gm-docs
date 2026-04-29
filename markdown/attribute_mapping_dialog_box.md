##### Attribute Mapping Dialog Box {#t342897 .heading5}

This dialog box displays when you click a field and then the
corresponding cell button from the **Attribute Mapping** column of the
**Target output to database grid** on the **Feature Sets** tab of the
**Schema Remodeler** dialog box.

This dialog box lets you define and view the field mappings in column
format or in an expanded, side-by-side view.  The [expanded attribute
mapping
view](expanded_attribute_mapping_view.htm "Expanded Attribute Mapping View"){#h343030
.jumptemplate target="_self"} includes additional options that help you
to visualize the mappings.  You can switch to and from the expanded view
using the Expand and Collapse buttons, respectively.

### Dialog Box Options {#dialog-box-options .heading3}

![](o343011.png){#f343011 .hgdalloutputslinkedgeomediatemplate
height="22" width="23" vspace="0" hspace="0" align="bottom" border="0"}
(Expand)/ ![](o343012.png){#f343012 .hgdalloutputslinkedgeomediatemplate
height="20" width="21" vspace="0" hspace="0" align="bottom" border="0"}
(Collapse)

Let you switch to and from the [expanded attribute mapping
view](expanded_attribute_mapping_view.htm "Expanded Attribute Mapping View"){#h343030_2
.jumptemplate target="_self"}, respectively.  The expanded, side-by-side
view includes additional options that help you visualize the mappings.

**Map source fields to target fields**

The grid that contains the attribute mappings.

**Source Field Name**

Selecting a grid cell from this column displays a drop-down list that
lets you select the source attribute to map.  This cell also displays
the selected field name after it is mapped.  In addition, in the
expanded view only, entries for **Constant** and **Sequence** are
displayed in the list, letting you easily map a target attribute to a
[constant](constant_dialog_box.htm "Constant Dialog Box"){#h343032
.jumptemplate target="_self"} or
[sequence](sequence_dialog_box.htm "Sequence Dialog Box"){#h343033
.jumptemplate target="_self"}, respectively.

**Target Field Name**

This column displays all of the target attributes in the selected output
table, and the attributes in this column cannot be edited.

**Global**

Checking this check box for a specific attribute mapping lets you
designate the attribute mapping as a global mapping.  If checked, the
attribute mapping definition, including any picklist mapping, is saved
as a global mapping.  Any time a feature is selected for mapping, the
global mappings are checked first for any matches.  If any are found,
that mapping is automatically displayed in the field mapping dialog and
you can accept it or modify it before finalizing the mappings for that
feature.

Unchecking the **Global** check box shows the following prompt:

![](915523.png){#f915523 height="148" width="362" vspace="0" hspace="0"
align="bottom" border="0"}

Clicking **Yes** will remove the Global setting for mappings of the
selected source and target pair from all feature sets.

Clicking **No** will remove the currently selected source and target
pair from the global mapping. This will allow you to override an
attribute mapping's global setting, to define a different source field
for the selected target field, and to exclude it from any further global
setting updates. When a new feature set is defined, the global setting
will continue to be honored.

Clicking **Cancel** will cancel the change.

**Find Exact**

Attempts to match source fields with target fields based on field name
and type.

**Map Picklist**

This button is enabled when the selected source or target field has an
associated picklist.  When selected, the **Map Picklist** dialog box
displays to let you [map the
picklist](mapping_a_picklist.htm "Mapping a Picklist"){#h342971
.jumptemplate target="_self"}.

**OK**

Saves the settings in the Attribute Mapping dialog box.

**Cancel**

Does not save the settings in the Attribute Mapping dialog box.
