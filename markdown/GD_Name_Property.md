# Name Property

### Description

For the **GDatabase** object, the **Name** property returns a string
specifying the database. For some this is the path to a file. For others
it is an identifier.

For objects other than the **GDatabase** object, the **Name** property
returns the name of the object.

The **Name** property can be set for some objects (refer to the **Data
Type** section of this topic).

### Syntax

object.**Name**

### Elements

**object**

Required. The **GDatabase**, **GField**, **GIndex**, **GRecordset**, or
**GTableDef** object.

### DataType

Read-write String for **GField** and **GTableDef** objects.

Read-only String for all objects not listed as read-write.

### Remarks

The **Name** property of a **GTableDef** object is not the same as the
name of an object variable to which it is assigned.
