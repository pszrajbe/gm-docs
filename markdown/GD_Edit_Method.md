# Edit Method

### Description

The **Edit** method copies the current record from a dynaset-type
**GRecordset** object to the copy buffer for subsequent editing. The
edited record remains in the copy buffer until the recordset is updated,
the edit is canceled, the recordset is closed, or the record pointer is
repositioned.

### Syntax

object.**Edit**

### Elements

**object**

Required. A Dynaset-type **GRecordSet** object.

### Remarks

Calling the **Edit** method without a current recordset results in an
error.

Calling the **Edit** method for a recordset that is not a dynaset
results in an error.
