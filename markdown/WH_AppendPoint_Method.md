# AppendPoint Method

### Description

The **AppendPoint** method adds a **Point** object to the
**GeometryDigitizeService** object. The **Point** object must exist
before the **AppendPoint** method can be used. Optionally, a geometry
object currently appended to the **GeometryDigitizeService** object can
be specified to receive the point. If the **GeometryDigitizeService**
object contains more than one geometry object and an individual geometry
object is not specified, all geometry objects receive the point.

### Syntax

object.**AppendPoint(*point, Item*)**

### Elements

**object**

Required. The **GeometryDigitizeService** object.

**point**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description:*** The **Point** object to append.

**Item**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The specific geometry object in the
**GeometryDigitizeService** object that is to receive the point. The
item can be designated by the variable used for the geometry object when
it was appended to the collection or by its index within the collection.

### Remarks

The number of points accepted the **GeometryDigitizeService** object
depend on the geometry object(s) append to the collection. For example,
a **RectangleGeometry** object requires two and only two points, whereas
a **PolyGonGeometry** object requires more than three points.
