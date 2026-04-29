# ItemSelected Event

### Description

The **ItemSelected** event is fired when the user clicks a leaf node or
any other selectable node (as specified by the **TargetImageIndexes**
property) in the drop-down treeview.

### Syntax

object\_**ItemSelected(*sender, e*)**

### Elements

**object**

Required. The **GMDropDownTreeviewDotNet** control.

**sender**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The drop-down treeview.

**e**

***I/O***: Input ***R/O***: Required ***DataType***:
Intergraph.GeoMedia.Controls.ItemSelectedEventArgs\
***Description***: The **ItemSelectedEventArgs** object which contains a
property of the selected C# tree node object that was clicked by the
user.

### Remarks

If the **TargetImageIndexes** property is not set, **ItemSelected**
event is fired for all leaf node clicks. If the **TargetImageIndexes**
property is set, this event is fired only when the image index of the
selected node is one of the specified indexes in **TargetImageIndexes**.

This event lets you examine the selected node and act based on it. The
event provides the selected node object that was clicked.
