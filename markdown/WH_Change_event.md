# Change Event

### Description

The **Change** event event is fired after a **GMProperty** name or value
has changed, or when a **GMProperty** has been appended to, or removed
from, the **GMProperties** collection.

### Syntax

object\_**Change(*Name, Value, ChangeType*)**

### Elements

**object**

Required. The **GMProperties** object.

**Name**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The name of the **GMProperty** that was changed.

**Value**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: The value of the **GMProperty** that was changed.

**ChangeType**

***I/O***: Input ***R/O***: Required ***DataType***: Short\
***Description***: The possible *ChangeType* values are as follows:

*gmpctName* --- 1 --- Name of GMProperty has changed.

*gmpctValue* --- 2 --- Value of GMProperty has changed.·

*gmpctAppended* --- 3 --- GMProperty was appended to the collection.

*gmpctRemoved* --- 4 --- GMProperty was removed from the collection.

### Remarks
