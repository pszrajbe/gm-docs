# Recordset Property

### Description

The **Recordset** property specifies the record set associated with the
query.

### Syntax

object.**Recordset**

### Elements

**object**

Required. The **Query** object.

### DataType

Read-only object

### Remarks

Only the recordset from the **Query** object can be retrieved. The
recordset is automatically associated with the object when the **Query**
object is retrieved through the recordset's **GetExtension("Name")**
method.
