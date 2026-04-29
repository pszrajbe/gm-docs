# NextRing Property

### Description

The **NextRing** property returns the next ring in the collection. It
can return Nothing if no more rings exist in the collection.

### Syntax

object.**NextRing**

### Elements

**object**

Required. The **TopoRings** object.

### DataType

Read-only **TopoRing**\*

### Remarks

Use the **ResetNextRing** method at first to receive the first ring or
to restart after reaching the end of the collection.
