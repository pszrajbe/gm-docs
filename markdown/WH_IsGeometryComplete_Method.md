# IsGeometryComplete Method

### Description

The **IsGeometryComplete** method returns a Boolean value indicating if
a geometry is complete. For example, if the geometry object appended to
the **GeometryDigitizeService** object is a **RectangleGeometry**
object, this method returns a **True** value after the second point has
been appended.

The **IsGeometryComplete** method can test all geometries in the
**GeometryDigitizeService** object or test an individual geometry in the
collection.

### Syntax

object.**IsGeometryComplete(*Item*)**

### Elements

**object**

Required. The **GeometryDigitizeService** object.

**Item**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** A specific geometry object in the
**GeometryDigitizeService** object. The item can be designated by the
variable used for the geometry object when it was appended to the
collection or by its index within the collection.

### Return Value

***DataType:*** Boolean\
***Description:*** Returns a **True** value if the geometry is complete.
Otherwise, this method returns a **False** value.

### Remarks
