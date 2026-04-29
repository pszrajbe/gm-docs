# SelectedNode Property

### Description

The **SelectedNode** property returns or sets the treeview node that
corresponds to the current selection in the combo box.

### Syntax

object.**SelectedNode**

### Elements

**object**

Required. The **GMDropDownTreeview** control.

### DataType

Read-Write Object

### Remarks

The default value is NULL. Returns or sets the selected node. When a
node object is set on this property, it is validated to be a leaf node.
If it is a leaf node, it is selected. If the **TargetImageIndexes**
property is set, the node provided should be a node with the image index
from one of the indexes specified in the **TargetImageIndexes**.

To set the selected item, the user must set this property or the
**SelectedItem** property and should NOT use the Treeview\'s
**SelectedItem** property.

It is possible for the selected item of the treeview to be changed by
the user by selecting a non-leaf node. In this case, the drop-down is
rolled up by the user\'s clicking outside of the control extents. This
results in the treeview\'s selected item being different from the
combobox\'s selected item. In this case, the selected item of the
combobox does not change.
