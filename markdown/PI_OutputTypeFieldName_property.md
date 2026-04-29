# OutputTypeFieldName Property

### Description

The **OutputTypeFieldName** property sets or gets the name of the field
in the output recordset that contains the type of the corresponding
geometry.

### Syntax

object.**OutputTypeFieldName**

### Elements

**object**

Required. The **TopoGeometryPipe** object.

### DataType

Read/Write String

### Remarks

The values in this field will be one of the following constants:

- *gmtpEdge* - 1; geometry for topological edge
- *gmtpFace* - 2; geometry for topological face
- *gmtpNode* - 4; geometry for topological node
