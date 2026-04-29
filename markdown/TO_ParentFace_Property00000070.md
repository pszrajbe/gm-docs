# ParentFace Property

### Description

The **ParentFace** property returns the **TopoFace** associated with an
edge that is interior to a face.

### Syntax

object.**ParentFace**

### Elements

**object**

Required. The **TopoEdge** object.

### DataType

Read-only **TopoFace**

### Remarks

It returns NULL (Nothing) if the edge separates two different faces.
