# SelectedCellColumnCount Property

### Description

The **SelectedCellColumnCount** property returns the number of columns
referenced by the selected cells.

------------------------------------------------------------------------

**Note:** The **SelectedCellColumnCount** property returns a value of 0
if the selection method was by row or by column.

------------------------------------------------------------------------

### Syntax

object.**SelectedCellColumnCount**

### Elements

**object**

Required. The **GMDataview** object.

### DataType

Read-only Long

### Remarks

This property is only applicable if the selection type is *dtCellType*.
