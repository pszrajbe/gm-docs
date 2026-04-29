# TargetImageIndexes Property

### Description

The **TargetImageIndexes** property takes as input an array of integers
that represent the image indexes of nodes that should trigger roll-up of
treeview (drop down) and firing of the **ItemSelected** event.

### Syntax

object.**TargetImageIndexes**

### Elements

**object**

Required. The **GMDropDownTreeviewDotNet** object.

### DataType

Read-Write Object (integer/array of integers)

### Remarks

This property is not required. The default value is -1. Input should be
an integer or array of integers.

When not specified, the roll-up action is triggred when leaf nodes are
selected. When the **TargetImageIndexes** is provided, it implies that
the client wants to control the roll-up action based on the type of
nodes. In such cases, the selectable nodes may be leaf or non-leaf
nodes. This also enables the client to not select certain leaf nodes(for
example, on click of empty "Queries" or empty categories nodes). The
image indexes correspond to the index of images in the ImageList that is
associated with the treeview of the control. The drop down is rolled up
only when a node with the image index designated as the target image
index is clicked.
