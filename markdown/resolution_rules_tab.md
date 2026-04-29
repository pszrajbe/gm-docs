#### Resolution Rules Tab {#t341856 .heading4}

This tab displays when you select a feature class match on the
**[Add/Modify Edge Match Class
Matches](add_modify_edge_match_class_matches_dialog_box.htm "Add/Modify Edge Match Class Matches Dialog Box"){#h342522
.jumptemplate target="_self"}** [dialog
box](add_modify_edge_match_class_matches_dialog_box.htm "Add/Modify Edge Match Class Matches Dialog Box"){#h342522_2
.jumptemplate target="_self"}, click **Add/Modify Rules**, and click the
**Resolution Rules** tab.  Use it to enter and modify parameters that
are used to resolve edge match conditions found between matched feature
classes.

The parameters on this tab are displayed in the units set on the **Units
and Formats** tab of the **GeoWorkspace Coordinate System** dialog box.

### Tab Options {#tab-options .heading3}

**Feature class matches**

This grid contains all of the rules that have been created.  Each row in
the grid corresponds to the same row in the **[Detection
rules](detection_rules_tab.htm "Detection Rules Tab"){#h342523
.jumptemplate target="_self"}**
[tab](detection_rules_tab.htm "Detection Rules Tab"){#h342523_2
.jumptemplate target="_self"} grid.  The parameters that dictate how
edge matches are resolved for these feature class matches are displayed.
 To edit the parameters, double click the cells.

When new feature class matches are created on the **Detection rules**
tab, a new entry in this grid is created and populated with the default
resolution parameters listed on the **[Default
Parameters](default_parameters_dialog_box.htm "Default Parameters Dialog Box"){#h342537
.jumptemplate target="_self"}** [dialog
box](default_parameters_dialog_box.htm "Default Parameters Dialog Box"){#h342537_2
.jumptemplate target="_self"}.

**Row Number**

Select a row by clicking the row number.

**Rule Name**

The name of the rule.

**Feature Class 1 Weight**

The amount of influence Connection 1 has in determining merge points.
 The sum of this field and the **Feature Class 2 Weight** field equals
100.  Assigning a value to either of these fields causes the other field
to adjust accordingly.

**Feature Class 2 Weight**

The amount of influence Connection 2 has in determining merge points.
 The sum of this field and the **Feature Class 1 Weight** field equals
100.  Assigning a value to either of these fields causes the other field
to adjust accordingly.

**Adjustment Distance**

The distance that dictates how far along a line the adjustment of its
geometry should occur.

**Reset To Defaults**

Resets the values of the selected rows back to the values indicated on
the **Default Parameters** dialog box.  A confirmation box displays to
ensure that you want to take this action.

**Default Parameters**

Displays the **[Default
Parameters](default_parameters_dialog_box.htm "Default Parameters Dialog Box"){#h342537_3
.jumptemplate target="_self"}** [dialog
box](default_parameters_dialog_box.htm "Default Parameters Dialog Box"){#h342537_4
.jumptemplate target="_self"}, from which the default parameters can be
specified.
