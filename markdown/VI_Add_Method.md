# Add Method

### Description

The **Add** method adds a GMObject to a collection object. This
collection object can be the **DisplayedObjects** object or a
**LocatedObjectsCollection** object.

### Syntax

object.**Add(*pObject*)**

### Elements

**object**

Required. The **DisplayedObjects** or **LocatedObjectsCollection**
collection object

**pObject**

***I/O***: Input ***R/O:*** Required ***DataType:*** Object\
***Description:*** The GMObject to add.

### Remarks

Duplicate objects are not permitted in a
[**DisplayedObjects**](VI_DisplayedObjects_Object.htm) collection.
Therefore, use the [**IsEqual**](VI_IsEqual_Method.htm) method and the
[**Delete**](VI_Delete_Method.htm) method to identify and eliminate
duplicate GMObjects before adding them to a **DisplayedObjects**
collection. **Note**: Objects owned by the **DisplayedObjects**
collection object are GMObjects. GMObjects are objects that support the
**IsEqual** method. These objects can include geometry objects, raster
objects, recordset objects, and record objects. The properties and
methods extended to an item in the **DisplayedObjects** collection vary
depending on its GMObject type.
