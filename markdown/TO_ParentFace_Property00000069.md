# ParentFace Property

### Description

The **ParentFace** property returns the **TopoFace** associated with a
node that is isolated within a face.

### Syntax

object.**ParentFace**

### Elements

**object**

Required. The **TopoNode** object.

### DataType

Read-only **TopoFace**\*

### Remarks

It returns NULL (Nothing) if there are edges incident to the node.
