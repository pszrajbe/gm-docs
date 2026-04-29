# IsHole Property

### Description

The **IsHole** property identifies whether the input geometry component
that corresponds to the **TopoChain** is a hole in a boundary geometry.

### Syntax

object.**IsHole**

### Elements

**object**

Required. The **TopoChain** object.

### DataType

Read-only Boolean

### Remarks

It always returns False if **Dimension** is not equal to 2.
