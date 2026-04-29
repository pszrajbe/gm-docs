# Status Property

### Description

The **Status** property returns a value indicating if the connection is
opened or closed. Select the **Constant** button above for a list of
Connection Status constant values and names.

### Syntax

object.**Status**

### Elements

**object**

Required. The **Connection** object.

### DataType

Read-only Long

### Remarks

When the connection is "open read-only" or "open writeable", there is a
physical connection to a warehouse and the list of all features
available for that warehouse can be seen. When the connection is closed,
there is no longer a physical connection to a warehouse and no features
created from that warehouse can be accessed or displayed.
