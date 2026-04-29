# SelectedItem Property

### Description

The **SelectedItem** property sets or gets the full path of a node in
the treeview. When set, it selects the corresponding node after
validation.

### Syntax

object.**SelectedItem**

### Elements

**object**

Required. The **GMDropDownTreeviewDotNet** object.

### DataType

Read-Write String

### Remarks

Default value: if a node is selected, the property returns the full path
of node; otherwise, it returns NULL. Setting this property triggers a
search for the node in the treeview using the full path. If the node is
found, it determines if it is a selectable node by validating it with
the **TargetImageIndexes** property value. If the node is selectable, it
selects it. If the full path provided is invalid or if the node is not
selectable, the current selection is cleared.

To set the selected item, you must set the **SelectedNode** property or
use this property, and should not use the Treeview's **SelectedItem**
property.
