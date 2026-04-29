# Name Property

### Description

The **Name** property allows the caller to set or get the unique name
for the connection. The name is used as the string-based index to the
**Connections** collection.

### Syntax

object.**Name**

### Elements

**object**

Required. The **Connection** object.

### DataType

Read-Write String

### Remarks

Required; no default value; must be unique among all connections in the
collection.

The Name property may be edited without closing the connection.
