## Copy Parallel Dockable Control {#t131626 .heading2}

Open this dockable control by selecting **Vector \> Feature \> Copy
Parallel** (GeoMedia Professional). This dockable control lets you
select the feature class and offset distance, and provides an option to
preserve the height values of the original feature for a parallel copy
of a feature.

### Options {#options .heading3}

**Target**

Displays features from all read-write
[warehouse](javascript:toggleInline('130799') "warehouse"){#h130799
.expandinginlinetemplate target="_self"}[ Source of geographic data for
the software.]{#d130799 .expandinginline style="display:none"}
[connections](javascript:toggleInline('130801') "connection"){#h130801
.expandinginlinetemplate target="_self"}[ The link between a
GeoWorkspace and a warehouse.]{#d130801 .expandinginline
style="display:none"} , reference features, and categories, organized in
a tree structure. Select a feature class from connections, reference
features, or categories to copy parallel from the drop-down list.

**Offset**

Dynamically shows the offset distance of the cursor from a selected
feature. You may enter the offset distance for the copied feature in
this text box if the **Lock offset** button is pressed.

**Lock offset**

Select to lock the offset to the value specified in the **Offset** text
box or to allow keyin of a new value in the **Offset** text box.

**Preserve height**

Check or uncheck this box to determine the Z values of the copied
feature.  If checked, which is the default, the height values are
preserved for points in the original feature that correspond to points
in the copied feature.  If unchecked, the height of every point of the
new geometry is set to the height of the target point.  If the target
point comes from the mouse, the value is the default height. If the
target point comes from a key in, the value could either be the default
height (if no Z value is specified) or the height value that the user
enters on the **[Precision
Coordinates](precision_coordinates_dockable_c.htm "Precision Coordinates Dockable Control"){#h130841
.jumptemplate target="_self"}** dockable control.
