# IsMember Method

### Description

The **IsMember** method determines if a specified object is a member of
the **SelectedObjectsCollection** collection object. If this method
returns a **True**, the tested object is a member of the collection
object.

### Syntax

object.**IsMember(*pGMObject*)**

### Elements

**object**

Required. The **DocSelectedObjects** object.

**pGMObject**

***I/O***: Input ***R/O:*** Required ***DataType:*** GMObject object\
***Description:*** The object to test.

### Return Value

***DataType:*** Boolean\
***Description:*** **True** if object tested is already a member of the
**DocSelectedObjects** collection object; otherwise, this method returns
a **False**.

### Remarks

The object being tested by this method cannot be strong-typed defined.
