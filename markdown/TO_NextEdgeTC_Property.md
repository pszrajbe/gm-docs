# NextEdge Property

### Description

The **NextEdge** property returns the next edge in the sequence of edges
that represent the **TopoChain**. Each returned edge is oriented in such
a way that its geometry goes in the same direction as the direction in
which the original geometry was digitized.

### Syntax

object.**NextEdge**

### Elements

**object**

Required. The **TopoChain** object.

### DataType

Read-only TopoEdge\*

### Remarks

Use the **ResetNextEdge** method at first to receive the first edge in
the sequence of directed edges that represent the **TopoChain**.

It returns NULL (Nothing in VB) if the previously returned edge was the
last in the sequence.
