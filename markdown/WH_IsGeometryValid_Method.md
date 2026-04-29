# IsGeometryValid Method

### Description

The **IsGeometryValid** method returns a Boolean value indicating if a
geometry is valid. For example, if the geometry object appended to the
**GeometryDigitizeService** object is a **PolygonGeometry** object, this
method returns a **True** value after the third point has been appended.

The **IsGeometryValid** method can test all geometries in the
**GeometryDigitizeService** object or test an individual geometry in the
collection.

### Syntax

object.**IsGeometryValid(*Item*)**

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
***Description:*** Returns a **True** value if the geometry is valid.
Otherwise, this method returns a **False** value.

### Remarks
