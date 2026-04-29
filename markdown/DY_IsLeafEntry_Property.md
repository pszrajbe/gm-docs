# IsLeafEntry Property

### Description

The **IsLeafEntry** property returns a value of True if the legend entry
is considered to be a leaf. If not, it returns False.

### Syntax

object.**IsLeafEntry**

### Elements

**object**

Required. The **LegendEntry** object.

### DataType

Read-Only Boolean

### Remarks

The property is True if there are no child legend entries or if the
children in both collections are connected to the same parent object (no
matter how deep the hierarchy).
