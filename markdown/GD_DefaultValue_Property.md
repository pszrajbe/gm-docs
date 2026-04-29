# DefaultValue Property

### Description

The **DefaultValue** property returns the default value of a **GField**
object.

### Syntax

object.**DefaultValue**

### Elements

**object**

Required. The **GField** object.

### DataType

The read/write characteristics depend on the object owning the
**GField** object as follows:

**GIndex** Not Supported

**GRecordset** Read-only String

**GTableDef** Read-write String before the **GField** object is appended
to its collection; Read-only String after the **GField** object is
appended to its collection

### Remarks

Not supported by **GIndex**.
