# Size Property

### Description

The **Size** property sets or gets the maximum size (in bytes) of a
**GField** object that contains text or the fixed size of a **GField**
object that contains text or numeric values.

### Syntax

object.**Size**

### Elements

**object**

Required. The **GField** object.

### DataType

For a **GField** object owned by a **GTableDef.GFields** collection
object:

Read-write Long before the **GField** object is appended to the
**GTableDef.GFields** collection; Read-only Long after the **GField**
object is appended.

For a **GField** object owned by a **GRecordset.GFields** collection
object:

Read-only Long

Not supported for **GField** object owned by a **GIndex.GFields**

### Remarks
