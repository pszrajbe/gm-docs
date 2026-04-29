# Value Property

### Description

The **Value** property represents the current value of the SQL
parameter.

### Syntax

object.**Value**

### Elements

**object**

Required. The **SQLParameter** interface.

### DataType

Read-Write VARIANT

### Remarks

For parameters of type *xsqlRecordset*, this property is read-only and
returns an error if it is set. After **Execute** is called, this
property returns a dispatch pointer to a read-only **GRecordset**
object.
