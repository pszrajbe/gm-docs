# GetExtension Method

### Description

The **GetExtension** method is used to retrieve an object that is
specified by an extension name. The object that supports the extension
is the **GFeature** object. The programmer can request the
**GExtensions** interface on this object. When retrieved, the programmer
can use the **GetExtension** method to request a **GRecordset** object
from the feature. The extension name is \"Recordset\".

### Syntax

object.**GetExtension(*strName*)**

### Elements

**object**

Required. The **GExtensions** interface.

**strName**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The extension name.

### Return Value

***DataType***: Object\
***Description***: The dispatch interface to the extension requested.

### Remarks
