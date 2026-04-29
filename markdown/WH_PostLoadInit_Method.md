# PostLoadInit Method

### Description

The **PostLoadInit** method performs any additional initialization for
the connection that was not performed during the last load. Typically,
this method is used when the **Connection** object was loaded but there
was a user interrupt prior to making the connection to the
**GDatabase**. In this case, the **PostLoadInit** method completes the
connection.

### Syntax

object.**PostLoadInit**

### Elements

**object**

Required. The **Connection** object.

### Remarks
