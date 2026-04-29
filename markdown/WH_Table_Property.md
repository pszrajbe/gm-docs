# Table Property

### Description

The **Table** property sets or gets the name of the database table name.

------------------------------------------------------------------------

**Note:** This property must be set before referencing the
**OutputRecordset** property.

------------------------------------------------------------------------

### Syntax

object.**Table**

### Elements

**object**

Required. The **OriginatingPipe** object.

### DataType

Read-write String

### Remarks

The table name must be for a table presently existing in the database
pointed to by the **Connection** object from which the
**OriginatingPipe** object was created. Once the output recordset has
been retrieved, the table may not be changed.
