#### Detection Rules Tab {#t341849 .heading4}

This tab displays when you select a feature class match on the
**[Add/Modify Edge Match Class
Matches](add_modify_edge_match_class_matches_dialog_box.htm "Add/Modify Edge Match Class Matches Dialog Box"){#h342522
.jumptemplate target="_self"}** [dialog
box](add_modify_edge_match_class_matches_dialog_box.htm "Add/Modify Edge Match Class Matches Dialog Box"){#h342522_2
.jumptemplate target="_self"} and click **Add/Modify Rules**.

This tab allows you to create and modify feature class match rules.  The
parameters you enter are used to determine whether an edge match
condition exists between the feature classes involved in the rule.

The parameters on this tab are displayed in the units set on the **Units
and Formats** tab of the **GeoWorkspace Coordinate System** dialog box.

### Tab Options {#tab-options .heading3}

**Feature class match**

**Connection 1 feature class**

Displays the name of the Connection 1 feature class from the selected
feature class match.

**Connection 2 feature class**

Displays the name of the Connection 2 feature class from the selected
feature class match.

**Rules**

**Rule Name**

The name specified when the rule was added (see **Add** below).

**XY Separation**

The maximum two-dimensional distance between the endpoint of Line A and
the endpoint of Line B.  This value must be a positive number. .

**Orientation**

The relative angle between the ending segments of Feature A and Feature
B.  The angle must be the between 0 and 90 degrees.

**Z Offset**

The difference in the Z coordinates of two matching endpoints. This
value must be a positive number.

**Attribute Filter**

Indicates whether attribute filters have been created for the rule.

**Attribute Comparison**

Indicates whether an attribute comparison has been created for the rule.

**Auto Fix**

Indicates whether edge match candidates found by the rule are
automatically fixed.

**Add**

Click to specify a name for a new rule.  On the **Add Rule** dialog box,
type a name (unless you want to use the default), and click **OK**.  The
rule is added to the **Rules** grid..

**Move buttons**

Allow you to control the order in which the rules are executed.

![](o342533.png){#f342533 .hgdalloutputslinkedgeomediatemplate
height="22" width="24" vspace="0" hspace="0" align="bottom" border="0"}
Move First

Moves the highlighted rule to the top of the grid.

![](o342534.png){#f342534 .hgdalloutputslinkedgeomediatemplate
height="22" width="24" vspace="0" hspace="0" align="bottom" border="0"}
Move Up

Moves the highlighted rule up one row.

![](o342535.png){#f342535 .hgdalloutputslinkedgeomediatemplate
height="22" width="24" vspace="0" hspace="0" align="bottom" border="0"}
Move Down

Moves the highlighted rule down one row.

![](o342536.png){#f342536 .hgdalloutputslinkedgeomediatemplate
height="22" width="24" vspace="0" hspace="0" align="bottom" border="0"}
Move Last

Moves the highlighted rule to the bottom of the grid.

**Reset To Defaults**

Resets the values of the selected rows back to the values indicated on
the **[Default
Parameters](default_parameters_dialog_box.htm "Default Parameters Dialog Box"){#h342537
.jumptemplate target="_self"}** [dialog
box](default_parameters_dialog_box.htm "Default Parameters Dialog Box"){#h342537_2
.jumptemplate target="_self"}.  A confirmation dialog displays before
the values are reset.

**Measure XY Separation**

Lets you specify the XY separation parameter by clicking near and
snapping to the endpoints of two features in the map window.  The
distance between the points is the XY separation parameter for the
selected rule.  When selecting points, all \"snap to\" locations are
highlighted in the map view.  Multiple sets of points can be selected,
allowing you to use the distances between multiple features.  If
multiple sets of points are used, the set with the largest distance is
assigned as the XY separation parameter.  Terminate the measuring
process with a double click.

**Attribute Filter**

Click to display the **[Attribute
Filters](attribute_filters_dialog_box_em.htm "Attribute Filters Dialog Box"){#h342538
.jumptemplate target="_self"}** [dialog
box](attribute_filters_dialog_box_em.htm "Attribute Filters Dialog Box"){#h342538_2
.jumptemplate target="_self"}, where you can add or modify an attribute
filter for the selected rule.

**Attribute Comparison**

Click to display the Attribute Comparisons dialog box, where you can add
or modify an attribute comparison for the selected rule.

**Remove**

Removes the selected row from the grid.  A confirmation dialog displays
before the row is removed.  Removing the row removes it only from the
grid; it is not removed from the database until you click **Save** on
the main dialog box.

**Default Parameters**

Displays the **[Default
Parameters](default_parameters_dialog_box.htm "Default Parameters Dialog Box"){#h342537_3
.jumptemplate target="_self"}** [dialog
box](default_parameters_dialog_box.htm "Default Parameters Dialog Box"){#h342537_4
.jumptemplate target="_self"}, where you can specify the default
parameters that are used when you add a new rule.
