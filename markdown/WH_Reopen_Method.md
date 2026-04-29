# Reopen Method

### Description

The **Reopen** method allows a closed recordset to be reopened. In
general, if you receive a recordset and are planning to perform
operations against the recordset, you should reopen the recordset. This
ensures that the recordset is valid and is a \"no-operation\" for an
open recordset.

### Syntax

object.**Reopen**

### Elements

**object**

Required. The **Notification** object.

### Remarks

Returns an error if the recordset cannot be opened.
