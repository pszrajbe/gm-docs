# SelectedCellRowCount Property

### Description

The **SelectedCellRowCount** property returns the number of rows of
cells in the current select set.

------------------------------------------------------------------------

**Note:** The **SelectedCellRowCount** property returns a value of 0 if
the selection method was by row or by column.

------------------------------------------------------------------------

### Syntax

object.**SelectedCellRowCount**

### Elements

**object**

Required. The **GMDataview** object.

### DataType

Read-only Long

### Remarks

This property is only applicable if the selection type is
*gmdvCellSelection*.
