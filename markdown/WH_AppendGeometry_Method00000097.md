# AppendGeometry (GeometryEditService) Method

### Description

The **AppendGeometry** method adds a geometry object (such as a
**RectangleGeometry** object) to the **GeometryEditService** object. At
minimum, the object requires a style object (such as a **LinearStyle**
object) before it can be appended. Optionally, a style object can be
supplied to define the geometry handle display characteristics.

### Syntax

object.**AppendGeometry(*Geometry, geometryStyle, keyPointStyle*)**

### Elements

**object**

Required. The **GeometryEditService** object.

**Geometry**

***I/O***: Input ***R/O:*** Required ***DataType:*** Geometry object\
***Description:*** The geometry object to append.

**geometryStyle**

***I/O***: Input ***R/O:*** Required ***DataType:*** Style object\
***Description:*** The style object with which to symbolize the geometry
object.

**keyPointStyle**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** A style object with which to symbolize the handles of
the geometry object.

### Remarks
