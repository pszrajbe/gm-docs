# Add (Compound Geometry) Method

### Description

The **Add** method adds a geometry object (such as a **LineGeometry**
object) to the **GeometryCollection**, **CompositePolylineGeometry**, or
**CompositePolygonGeometry** object.

### Syntax

object.**Add(*geometry*, *index*)**

### Elements

**object**

Required. The **GeometryCollection, CompositePolylineGeometry,** or
**CompositePolygonGeometry** object.

**geometry**

***I/O***: Input ***R/O:*** Required ***DataType:*** Geometry object\
***Description:*** The geometry object to add to the collection.

**index**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The location (index number) within the collection to
insert the geometry object. The index must be an integer type.
