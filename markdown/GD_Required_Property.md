# Required Property

### Description

The **Required** property specifies whether a **GField** or **GIndex**
object requires a non-null value. If this property is **True**, the
field or index requires a non-null value.

### Syntax

object.**Required**

### Elements

**object**

Required. The **GField** or **GIndex** object.

### DataType

Read-write Boolean for a **GIndex** object before it is appended to its
collection; Read-only Boolean after it is appended to its collection.

For a **GField** object, the read/write characteristics depend on the
object owning the **GField** object as follows:

**GIndex** Not Supported

**GRecordset** Read-write Boolean before the **GRecordset** is appended
to its collection; Read-only Boolean after it is appended to its
collection

**GTableDef** Read-write Boolean before **GField** object is appended to
the **GFields** collection; Read-only after it is appended to its
collection

### Remarks
