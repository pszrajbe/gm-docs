# Updatable Property

### Description

The **Updatable** property indicates whether changes can be made to the
database, record set, or table definition. If this property is **True**,
changes are permitted.

### Syntax

object.**Updatable**

### Elements

**object**

Required. The **Connection** object.

### DataType

Read-only Boolean.

### Remarks

For a **GRecordset** object, the update capabilities is set as an
argument of the **OpenRecordSet** method.

This property is only available when the connection is open.
