# SelectedList Property

### Description

The **SelectedList** property is a return collection that contains Long
values. These values are the list of map objects selected with the
**PickQuick** dialog. If the **MultipleSelect** property is set to
**True** the collection may contain one or more values. If the
**MultipleSelect** property is set to **False**, the collection can
contain only one value. Use the values in the collection as indices in
to the **LocatedObjects** collection to obtain the objects selected.

### Syntax

object.**SelectedList**

### Elements

**object**

Required. The **PickQuickDialog** object.

### DataType

Read-only Object
