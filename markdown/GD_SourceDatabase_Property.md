# SourceDatabase Property

### Description

The **SourceDatabase** property returns the name of the database that is
the source of the recordset that owns the field. This property is only
applicable for **GField** objects belonging to a **GTableDef** or a
**GRecordset** object.

### Syntax

object.**SourceDatabase**

### Elements

**object**

Required. The **GField** object.

### DataType

Read-only String

### Remarks

The value of **GField.SourceDatabase** should match the value of
**GDatabase.Name** so that client software can easily associate a field
with its database of origin.
