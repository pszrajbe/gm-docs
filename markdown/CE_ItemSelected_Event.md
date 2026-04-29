# ItemSelected Event

### Description

The **ItemSelected** event is fired when the user clicks a leaf node or
any other selectable node (as specified by the **TargetImageIndexes**
property) in the drop-down treeview.

### Syntax

object\_**ItemSelected(*SelNode*)**

### Elements

**object**

Required. The **GMDropDownTreeview** control.

**SelNode**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The TreeNode object that was selected by the user.

### Remarks

If the **TargetImageIndexes** property is not set, **ItemSelected**
event is fired for all leaf node clicks. If the **TargetImageIndexes**
property is set, this event is fired only when the image index of the
selected node is one of the specified indexes in **TargetImageIndexes**.

This event lets the user examine the selected node and act based on it.
The event provides the selected node object that was clicked.
