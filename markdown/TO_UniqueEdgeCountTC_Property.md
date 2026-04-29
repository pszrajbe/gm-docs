# UniqueEdgeCount Property

### Description

The **UniqueEdgeCount** property returns the number of different edges
in the chain. Each edge is counted only once even if it appears in the
chain multiple times.

### Syntax

object.**UniqueEdgeCount**

### Elements

**object**

Required. The **TopoChain** object.

### DataType

Read-only Long

### Remarks

The property is handy to determine whether the chain is
self-overlapping.

If the original linear geometry was self-overlapping, then the
**UniqueEdgeCount** property will return a smaller value than the
**EdgeCount** property.
