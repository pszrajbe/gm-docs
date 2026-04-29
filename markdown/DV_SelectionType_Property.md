# SelectionType Property

### Description

The **SelectionType** property returns the type of selection for the
current select set. The selection type can be selection by cell,
selection by column, selection by row, and so forth.

The **SelectionType** property is automatically set at the time of
selection. For example, clicking the row-select button automatically
sets the **SelectionType** property to *mdvRowSelection*.

Select the **Constant** button or a list of constant names and values.

### Syntax

object.**SelectionType**

### Elements

**object**

Required. The **GMDataview** object.

### DataType

Read-only Long

### Remarks

The selection type affects the validity of other properties. For
example, if the selection is by row, the **SelectedCellRowCount**
returns a value of 0. This is regardless of the fact that at least one
row is selected.
