# Remove Method

### Description

The **Remove** method removes the object specified by the index number
or Connection name and returns the removed **Connection** object.

### Syntax

object.**Remove(*Index*)**

### Elements

**object**

Required. The **Connections** collection object.

**Index**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** The index number or Connection name of the object to
be removed.

### Return Value

***DataType:*** **Connection** Object\
***Description:***

### Remarks

A **Connection** object cannot be removed if the **Connection**\'s
**OriginatingPipeCount** property is not zero. The removed
**Connection** object will be returned.
