# OutputRecordset Property

### Description

The **OutputRecordset** property generates the output recordset
containing the joined records from the two input recordsets. The output
recordset has the following characteristics:

- *Identity* - All rows produced by the join are identified as if they
  came from a new table. Thus, highlighting a join row does not cause
  the rows from the input recordsets to highlight.
- *Notification* - Notification is fully supported.
- *Extended metadata* - The joined recordset does not populate the
  extended metadata extension since the two recordset extended metadata
  extensions conflict. For example, both input recordsets have a primary
  geometry column.
- *Field naming* - All of the fields from both recordsets are contained
  in the output recordset. The fields from the left recordset always
  preserve their names. Fields from the right recordset preserve their
  names if these names don't match names from the left recordset. If
  there is a name conflict, a number is appended to the field names from
  the right recordset to make them unique.
- *Field position* - All of the fields from the left recordset are
  listed first, followed by all of the fields from the right recordset.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **EquijoinPipe** object.

### DataType

Read-only **GRecordset** object

### Remarks

The output recordset is generated automatically when the
**OutputRecordset** property is referenced. The **LeftRecordset**,
**RightRecordset**, and **JoinFieldNames** properties must be set before
referencing this property.
