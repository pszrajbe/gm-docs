# Delete (GRecordSet) Method

### Description

The **Delete** method deletes the current record in an open dynaset-type
**GRecordset** object. The **Delete** method removes the current record
from the collection. The deleted record remains current; however, once
another record is accessed the deleted record cannot be re-accessed. An
attempt to reference a deleted record in a **GRecordset** object is
invalid and produces an error.

### Syntax

object.**Delete**

### Elements

**object**

Required. A dynaset-type **GRecordset** object.

### Remarks

A record in the **GRecordset** object must be current before using the
**Delete** method. A trappable error occurs if the **Delete** method is
used when a record is not current.

Calling the **Delete** method for a snapshot-type **GRecordset** object
produces an error.
