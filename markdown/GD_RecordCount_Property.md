# RecordCount Property

### Description

The **RecordCount** property returns number of records in a recordset or
table.

### Syntax

object.**RecordCount**

### Elements

**object**

Required. The **GRecordset** or **GTableDef** object.

### DataType

Read-only Long.

### Remarks

The **RecordCount** property characteristics depend on the object as
follows:

**GRecordset** Returns the number of accessed records in the
**GRecordset**. The **RecordCount** property doesn\'t indicate how many
records are contained in a dynaset- or snapshot-type **GRecordset**
object until all records have been accessed. Once the last record has
been accessed, the **RecordCount** property indicates the total number
of undeleted records in the **GRecordset** object. IMPORTANT: The value
of the **GRecordset.RecordCount** property is reliable only after
accessing the last record, for either a dynaset- or a snapshot-type
recordset. To force the last record to be accessed, use the **MoveLast**
method on the **GRecordset** object. As records are deleted in a
dynaset-type **GRecordset**, the value of **RecordCount** decreases.

**GTableDef** Returns the number of records in the **GTableDef**. The
**RecordCount** property always reflects the number of records in the
table and is affected immediately as table records are added and deleted
by all users.
