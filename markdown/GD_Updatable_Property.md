# Updatable Property

### Description

The **Updatable** property indicates whether changes can be made to the
database, recordset, or table definition. If this property is **True**,
changes are permitted.

### Syntax

object.**Updatable**

### Elements

**object**

Required. The **GDatabase**, **GRecordset**, or **GTableDef** object.

### DataType

Read-only Boolean.

### Remarks

For a **GRecordset** object, the request to update is set as an argument
of the **OpenRecordSet** method. (if the server allows updates).
