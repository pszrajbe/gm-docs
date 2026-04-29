# BroadcastDatabaseChanges Method

### Description

The **BroadcastDatabaseChanges** method sends notification to all
recordset listeners of any change(s) that may affect their recordset
data.

### Syntax

object.**BroadcastDatabaseChanges(LocalOnly)**

### Elements

**object**

Required. The **Connection** object.

**LocalOnly**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Specifies whether all changes are to be broadcast
(FALSE) or only those changes made by the current session (TRUE). If
this argument is omitted, then the default will be to broadcast only
those changes made by the current session (TRUE).

### Remarks

Recordset listeners can only receive notification of changes to
recordsets received from **OriginatingPipe** objects

.

------------------------------------------------------------------------

Note: This method can only be applied to an open connection

------------------------------------------------------------------------
