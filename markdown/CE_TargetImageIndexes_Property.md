# TargetImageIndexes Property

### Description

The **TargetImageIndexes** property takes as input an array of integers
that represent the image indexes of nodes that should trigger the
roll-up of the treeview (drop-down) and the firing of the
**ItemSelected** event.

### Syntax

object.**TargetImageIndexes**

### Elements

**object**

Required. The **GMDropDownTreeview** control.

### DataType

Read-Write Variant (integer/array of integers)

### Remarks

Not required. The default value is -1. The input should be an integer or
array of integers.

When not specified, the roll-up action will be triggred when leaf nodes
are selected. When the **TargetImageIndexes** are provided, it is
implied that the client wants to control the roll-up action based on the
type of nodes. In such cases, the selectable nodes may be leaf or
non-leaf nodes. This also enables the client to not select certain leaf
nodes (for example, by clicking on empty \"Queries\" or categories
nodes). The image indexes correspond to the index of images in the
ImageList that is associated with the treeview of the control. The
drop-down will be rolled up only when a node that has the image index
designated as the target image index is clicked.
