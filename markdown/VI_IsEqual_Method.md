# IsEqual Method

### Description

The **IsEqual** method compares two objects to determine if they
reference the same record. This method returns a Boolean value
indicating the result of the comparison. If this value is **True**, both
objects reference the same record.

### Syntax

object.**IsEqual(*Object*)**

### Elements

**object**

Required. A GMObject object.

**Object**

***I/O***: Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** The GMObject to compare.

### Return Value

***DataType:*** Boolean\
***Description:*** Indicates if both objects reference the same record
in the record set.

### Remarks

The object to which the comparison is made must also be a GMObject (such
as a **GMRecordObject** object). A GMObject is an object that supports
the **IsEqual** method. Select the **Applies** **To** button for a
listing of applicable objects.
