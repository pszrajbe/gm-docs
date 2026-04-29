# Disconnect Method

### Description

The **Disconnect** method closes the connection.

### Syntax

object.**Disconnect**

### Elements

**object**

Required. The **Connection** object.

### Remarks

The **Disconnect** method does not delete the **Connection** object.
Therefore, the **Connection.Connect** method can reopen the connection.
Use the **Connections.Remove** method to delete the **Connection**
object.
