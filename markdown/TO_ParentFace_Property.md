# ParentFace Property

### Description

The **ParentFace** property returns the **TopoFace** that entirely
contains this face.

### Syntax

object.**ParentFace**

### Elements

**object**

Required. The **TopoFace** object.

### DataType

Read-only **TopoFace**

### Remarks

In the event that the face is contained only by the unbounded face, then
the **TopoFace** for the unbounded face (face 0) is returned. It returns
NULL if this face is the unbounded face (face 0).
