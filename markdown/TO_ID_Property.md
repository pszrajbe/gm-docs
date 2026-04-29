# ID Property

### Description

The **ID** property returns the index of the node, edge, face, or
feature that can be used to access it through the **GetNode**,
**GetEdge, GetFace,** or **GetFeature** method, respectively, of the
**TopoSystem** object.

### Syntax

object.**ID**

### Elements

**object**

Required. The **TopoNode, TopoEdge, TopoFace,** or **TopoFeature**
object.

### DataType

Read-only long

### Remarks

This property allows one to compare two objects. For example, if two
TopoFace objects have the same ID values, then they reference the same
entity.

The ID of the unbounded face is 0 (zero).
