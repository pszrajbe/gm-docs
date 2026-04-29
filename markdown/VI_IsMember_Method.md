# IsMember Method

### Description

The **IsMember** method determines if a specified object is a member of
the **DisplayedObjects, RecordsetObject**, or
**LocatedObjectsCollection** collection object. If this method returns a
**True**, the tested object is a member of the collection object.

### Syntax

object.**IsMember(*pObject*)**

### Elements

**object**

Required. The **DisplayedObjects**, **LocatedObjectsCollection**, or
**RecordsetObject** object.

**pObject**

***I/O***: Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** The object to test.

### Return Value

***DataType:*** Boolean\
***Description:*** **True** if object tested is already a member of the
collection; otherwise, this method returns a **False**.

### Remarks

The object being tested by this method cannot be strong-typed defined.
