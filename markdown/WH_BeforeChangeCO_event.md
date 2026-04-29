# BeforeChange Event

### Description

The **BeforeChange** event notifies listeners that a property of the
**Connection** object is being changed.

### Syntax

object\_**BeforeChange(*changeType, newValue, cancel*)**

### Elements

**object**

Required. The **Connection** object.

**changeType**

***I/O***: Input ***R/O***: Required ***DataType***: Long Integer\
***Description***: The property that is being changed - 1. Name, 2.
Description.

**newValue**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: The value that the property is being changed to.

**cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not this operation should be
terminated. A value of True indicates that the event handler wishes to
stop this operation. A value of False indicates that the operation
should be continued.

### Return Value

None

### Remarks
