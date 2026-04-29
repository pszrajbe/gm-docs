# List Property

### Description

The **List** property returns a list of the pick list entries in the
form of a **GRecordset**. The recordset will have one or more fields.
The first field corresponds to the value stored in the underlying
database. If only one field exists, the first field is also used as a
description field. If two or more fields exist, the second and
subsequent fields are used as description fields where the third, forth,
and so forth, fields are considered to be alternate descriptions.

### Syntax

object.**List**

### Elements

**object**

Required. The **GPickList** interface.

### DataType

Read-Only **GRecordset**

### Remarks
