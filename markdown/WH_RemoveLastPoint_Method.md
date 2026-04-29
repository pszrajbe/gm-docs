# RemoveLastPoint Method

### Description

The **RemoveLastPoint** method removes the last **Point** object
appended to the **GeometryDigitizeService** object. Optionally, the last
point appended can be removed from an individual geometry object in the
collection. If an individual geometry object is not specified, the
**RemoveLastPoint** method removes the point from any geometry object in
the collection to which it was appended.

### Syntax

object.**RemoveLastPoint(*Item*)**

### Elements

**object**

Required. The **GeometryDigitizeService** object.

**Item**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The geometry object in the
**GeometryDigitizeService** object from which to remove the last point
appended. The item can be designated by the variable used for the
geometry object when it was appended to the collection or by its index
within the collection.

### Remarks
