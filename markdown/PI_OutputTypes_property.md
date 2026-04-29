# OutputTypes Property

### Description

The **OutputTypes** property indicates which topology types should be
output.

### Syntax

object.**OutputTypes**

### Elements

**object**

Required. The **TopoGeometryPipe** object.

### DataType

Read/Write Long

### Remarks

The mask can be any combination of the following constants:

- *gmtpEdge* - 1; generate geometry for topological edges
- *gmtpFace* - 2; generate geometry for topological faces
- *gmtpNode* - 4; generate geometry for topological nodes
