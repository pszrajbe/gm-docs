# SelectedItem Property

### Description

The **SelectedItem** property sets or gets the FullPath of a node in the
treeview. When set, it selects the corresponding node after validation.

### Syntax

object.**SelectedItem**

### Elements

**object**

Required. The **GMDropDownTreeview** control.

### DataType

String

### Remarks

Default value: If a node is selected, it returns the full path of the
node; otherwise, it returns NULL. Setting this property triggers the
search for the node in the treeview using the full path. If the node is
found, it determines if it is a selectable node by validating it with
the value of the **TargetImageIndexes** property; if it is found to be
valid, it selects it. If the full path provided is invalid or if the
node is not selectable, the current selection is cleared.

To set the selected item, you must set the **SelectedNode** property or
use this property. You should not use the Treeview\'s **SelectedItem**
property.
