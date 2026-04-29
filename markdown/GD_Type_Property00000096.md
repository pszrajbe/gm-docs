# Type (GRecordSet) Property

### Description

The **Type** property indicates type of recordset.

Select the **Constant** button for a list of possible constant values.

### Syntax

object.**Type**

### Elements

**object**

Required. The **GRecordset** object.

### DataType

Read-only Integer.

### Remarks

The record set type is set as an argument of the **OpenRecordSet**
method. If the server does not support the requested type, it is
acceptable to perform the query and return a **GRecordset** of the type
supported by the server. The server is obligated to expose the correct
**GRecordset** type via **GRecordset**.**Type**.
