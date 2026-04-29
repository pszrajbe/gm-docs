# ReversedEdge Property

### Description

The **ReversedEdge** property returns the edge that is reversed relative
to the given edge.

### Syntax

object.**ReversedEdge**

### Elements

**object**

Required. The **TopoEdge** object.

### DataType

Read-only **TopoEdge**\*

### Remarks

The returned edge has the following characteristics:

edge.ID = edge.ReversedEdge.ID

edge.StartNode.ID = edge.ReversedEdge.EndNode.ID

edge.EndNode.ID = edge.ReversedEdge.StartNode.ID

edge.LeftRing.ID = edge.ReversedEdge.RightRing.ID

edge.RightRing.ID = edge.ReversedEdge.LeftRing.ID

edge.LeftFace.ID = edge.ReversedEdge.RightFace.ID

edge.RightFace .ID = edge.ReversedEdge.LeftFace.ID

edge.ParentFace.ID = edge.ReversedEdge.ParentFace.ID

(or both ParentFace(s) are Nothing)
