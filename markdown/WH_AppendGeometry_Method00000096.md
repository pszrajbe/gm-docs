# AppendGeometry (GeometryDigitizeService) Method

### Description

The **AppendGeometry** method adds a geometry object (such as a
**RectangleGeometry** object) to the **GeometryDigitizeService** object.
At minimum, the object requires a style object (such as a
**LinearStyle** object) before it can be appended. Optionally, a style
object can be supplied to define the geometry handle display
characteristics and the geometry can be specified as already containing
existing data (such as an origin, width, and height in the case of a
**RectangleGeometry** object).

### Syntax

object.**AppendGeometry(*Geometry, geometryStyle, keyPointStyle,
IsEmpty*)**

### Elements

**object**

Required. The **GeometryDigitizeService** object.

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

**IsEmpty**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** A Boolean flag specifying whether the input geometry
is empty (True) or contains existing data (False). The default value is
True - the geometry does not contain any existing data.

### Remarks

If the **isEmpty** flag is **True**, the geometry object is appended
without its points, height, width, and so forth (as applicable to the
geometry object) defined. The
[**AppendPoint**](WH_AppendPoint_Method.htm) method adds each point to
the geometry. Furthermore, the
[**IsGeometryComplete**](WH_IsGeometryComplete_Method.htm) method or the
[**IsGeometryValid**](WH_IsGeometryValid_Method.htm) method, as
applicable, determines if enough points exist.

The [**DynamicPoint**](WH_DynamicPoint_Method.htm) method style renders
the geometry object according the style object supplied to the
**AppendGeometry** method. If a handle style is included with geometry
object, the **DynamicPoint** method renders the geometry handles
according to the style.
